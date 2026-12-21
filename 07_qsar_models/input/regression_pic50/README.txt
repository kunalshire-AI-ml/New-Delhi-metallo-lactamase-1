TASK A -- predict pic50 (regression).
Measured 5-fold scaffold CV: RF ECFP4+desc RMSE 0.598, Spearman 0.892.
Controls: 1-NN ECFP4 RMSE 0.763, RF 3-descriptor 0.785, mean 1.580.
APPLICABILITY DOMAIN: trustworthy only at Tanimoto >= 0.4 to the
training set. Below 0.3 the error (1.76) exceeds the target SD (1.58).
Use for ranking analogues and docking survivors, NOT for screening a
diverse vendor library -- that is what Task B is for.
