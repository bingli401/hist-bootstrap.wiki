Justification:

1) The quarterly bootstrap and stitches to 1 year will generate more extreme scenarios, which leads to higher ETL. 
2) The mean and stdev are comparable to results from a rolling 1 year window. 

Our historical simulation (bootstrap):
  - 1 year return ETL 99% : -27.3%
  - 1 year return mean : 11.5%
  - 1 year return stdev : 13.6%

  - 1 year max-loss ETL 99% : -39.5%
  - 1 year max-loss mean : -8.2%
  - 1 year max-loss stdev : 9.6%

Comparing to a rolling 1 year window using the same historical data:
  - 1 year return ETL 99% : -15.9%
  - 1 year return mean : 10.8%
  - 1 year return stdev : 10.8%
  
  - 1 year max-loss ETL 99% : -31.7%
  - 1 year max-loss mean : -10.3%
  - 1 year max-loss stdev : 9.4%


If time allowed, we can compare to a normal distribution calibrated using historical data. and plot various distribution histogram to compare. 


Note : random seed is not set so it might produce different number when run at different time. 
