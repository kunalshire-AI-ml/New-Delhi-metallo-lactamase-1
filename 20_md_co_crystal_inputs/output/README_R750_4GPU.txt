FEP input set for the Dell PowerEdge R750
==========================================
Hardware read from your lshw output:
  CPU   2 x Intel Xeon Silver 4310 -> 12 cores each = 24 physical, 48 logical,
        2 NUMA nodes, 2.10 GHz base / 3.30 GHz turbo
  GPU   4 x "GA107GL [A2 / A16]" behind one PCIe switch = one NVIDIA A16 board
        carrying FOUR independent GA107 GPUs, 16 GB GDDR6 each
  RAM   128 GB (4 x 32 GB DDR4-3200; 24 of 32 DIMM slots empty)
  Disk  1.8 TB PERC H755

CONTENTS
  MDP/                   88 .mdp files + write_mdp.pl  (values UNCHANGED)
  run_parallel_4gpu.sh   the job file for this machine
  README_R750_4GPU.txt   this file


1. THE MDP FILES ARE IDENTICAL TO BOTH OTHER SERVERS
-----------------------------------------------------
Not one parameter value differs. This is deliberate. BAR compares energies
between neighbouring lambda windows, so every window must come from the same
Hamiltonian. Identical files mean you can split the 21 windows across all
three machines and analyse them together. Never change an mdp value on one
machine only.

pme_order = 4 remains required here too, because PME on any GPU supports
interpolation order 4 only.


2. HOW THE JOB FILE USES THE MACHINE
-------------------------------------
Default: 4 windows at a time, one per GPU, 6 physical cores each.

  worker 0 -> gpu 0, numa node 0, 6 cores
  worker 1 -> gpu 1, numa node 0, 6 cores
  worker 2 -> gpu 2, numa node 1, 6 cores
  worker 3 -> gpu 3, numa node 1, 6 cores

  * Each worker gets its own CUDA device via -gpu_id, so the four windows do
    not share a GPU.
  * Cores and memory are bound per worker with numactl, one NUMA node each.
    Workers are spread 2-and-2 across the sockets rather than all crowded
    onto whichever socket owns the A16, because idling 12 cores would cost
    far more than a remote PCIe hop. The script reads each GPU's numa_node
    from sysfs and prints a note where a worker's GPU is on the other node,
    so you can see the trade-off it made.
  * Only one logical cpu per physical core is used; the 24 hyperthread
    siblings are left alone.
  * Lambdas come from a flock-protected shared queue, so a worker that
    finishes early picks up the next window instead of idling. Tested: 21
    windows handed out exactly once, no duplicates, no gaps.
  * Any stage whose output .gro exists is skipped, so an interrupted run
    resumes.
  * EM gets only -nb gpu. integrator = steep is not a dynamical integrator,
    so PME, bonded and update cannot be offloaded.
  * Dynamics keep -update cpu, because GPU update is unsupported with the
    sd integrator.


3. WHY ONLY 4 WINDOWS AND NOT 8
--------------------------------
The A16 is a VDI card, not an HPC card. Each of its four GA107 GPUs has 1280
CUDA cores, 16 GB GDDR6 at 200 GB/s, and is rated 4.5 TFLOPS FP32. That is a
small fraction of a desktop compute card, so on this server the GPU, not the
CPU, is normally the limiting resource. Putting two windows on one GA107
mostly halves both of them instead of adding throughput, and it would cut
each window from 6 cores to 3 at the same time.

Set NJOBS=8 only if the benchmark in section 5 says it is faster. The script
handles it correctly either way (2 windows per GPU, 3 cores each).


4. HOW TO RUN
-------------
  cd <directory with CNP71.gro, topol.top and MDP/>
  unzip FEP_R750_4GPU.zip
  chmod +x run_parallel_4gpu.sh
  nohup bash run_parallel_4gpu.sh > parallel.log 2>&1 &

If gmx is not on PATH:
  GMX=/path/to/gmx nohup bash run_parallel_4gpu.sh > parallel.log 2>&1 &

Check the startup block it prints: GPU count, each GPU's NUMA node, and the
core block per worker. If it reports fewer than 4 GPUs, fix the driver first.

Monitor:
  tail -f parallel.log
  nvidia-smi                       # expect 4 gmx processes, one per GPU
  grep -h "Performance:" Lambda_*/NVT/nvt*.log


5. BENCHMARKING (do this before committing all 21 windows)
-----------------------------------------------------------
Back up MDP/, set nsteps = 20000 in MDP/md_*.mdp, then time LAMBDA_END=3 for:

    NJOBS=4  PME_ON=gpu     (default)
    NJOBS=4  PME_ON=cpu     (weak GPU, 6 idle-ish cores - often wins here)
    NJOBS=8  PME_ON=gpu

Read ns/day from the end of each md*.log and multiply by NJOBS. Aggregate
throughput is the number to maximise, never per-window ns/day and never the
nvidia-smi percentage.

PME_ON=cpu is worth real attention on this box specifically. With a 4.5
TFLOPS GPU and six cores per window that are otherwise only running the
free-energy kernel, moving the PME grid work back to the CPU can rebalance
the two. It is one variable at the top of the script.


6. WHAT TO EXPECT
------------------
This will be the slowest of your three servers for FEP: the fewest cores
(24 vs 48), the lowest clock, and four modest GPUs. Its advantage is that it
can run four windows fully independently with no GPU contention at all.

A reasonable split across all three machines, since the mdp files match:

  RTX 4090 server :  LAMBDA_START=0   LAMBDA_END=9
  Xeon 8260 server:  LAMBDA_START=10  LAMBDA_END=15
  R750 (this one) :  LAMBDA_START=16  LAMBDA_END=20

Adjust the shares after you have real ns/day from each. Then gather every
Lambda_*/Production_MD/md*.xvg into one directory and run gmx bar over the
whole set.


7. OPEN ITEMS, UNCHANGED FROM THE EARLIER REVIEW
--------------------------------------------------
  * This is the vdW leg only (coul_lambdas all zero). A second set of windows
    is needed for electrostatics: coul_lambdas 0 -> 1, vdw_lambdas all 0,
    couple-lambda0 = vdw-q, couple-lambda1 = vdw. Total dG is the sum.
  * couple-intramol = yes decouples the ligand's internal non-bonded
    interactions too; most ligand-decoupling protocols use "no".
  * Run one window without -maxwarn 2 and read the grompp warnings.
