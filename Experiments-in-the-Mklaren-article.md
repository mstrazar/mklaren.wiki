To reproduce experiments in the Mklaren article the appropriate scripts are provided in the directory ```./examples```.

_M. Stražar and T. Curk, “Learning the kernel matrix via predictive low-rank approximations,” arXiv Prepr. arXiv1601.04366, 2016._



The results in Table 1 and Table 2 were perfomred on standard regression datasets. Run the script with an argument for the selected dataset (```boston```, ```abalone```, ```comp```, ```bank```, ```pumadyn```, ```kin```).

    python delve_regression.py boston

You should see an output measuring RMSE with 5-fold cross-validation similar to this:

    Method  effective rank  iteration       lambda  RMSE
    Mklaren 2       0       0.001   4.41325780442
    Mklaren 4       0       0.01    3.94966183615
    Mklaren 6       0       0.001   3.63921945558
    Nystrom 2       0       0.001   6.34392606304
    Nystrom 4       0       0.001   5.20200325186
    Nystrom 6       0       0.001   5.408324075
    ICD     2       0       10.0    6.75779826505
    ICD     4       0       0.001   6.08314821847
    ICD     6       0       0.01    4.71146053762
    ...


The results in Figure 1 were obtained on the Blitzer sentiment analysis dataset. Run the script with an argument for the selected dataset (```books```, ```dvd```, ```electronics```, ```kitchen```).

    python blitzer.py books

You should see an output measuring RMSE with 5-fold cross-validation similar to this
  
    Method  effective rank  iteration       lambda  RMSE
    alignf  10      0       100.0   1.52161662723
    alignfc 10      0       100.0   1.52266542262
    uniform 10      0       100.0   1.52204695966
    align   20      0       10.0    1.51109393289
    Mklaren 20      0       0.1     1.43127095147
    alignf  20      0       100.0   1.50607955326
    alignfc 20      0       0.001   1.52336810004
    uniform 20      0       1000.0  1.51346904999
    align   40      0       1.0     1.4684637888
    Mklaren 40      0       0.1     1.3955945479
    ...