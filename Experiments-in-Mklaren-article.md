To reproduce experiments in the Mklaren article the appropriate scripts are provided in the directory ```./examples```.

    M. Stražar and T. Curk, “Learning the kernel matrix via predictive low-rank approximations,” arXiv Prepr. arXiv1601.04366, 2016.



The results in Table 1 and Table 2 were perfomred on standard regression datasets. Run the script with an argument for the selected dataset (```boston```, ```abalone```, ```comp```, ```bank```, ```pumadyn```, ```kin```).

    python delve_regression.py boston

You should see an output measuring RMSE with 5-fold cross-validation similar to this


The results in Figure 1 were obtained on the Blitzer sentiment analysis dataset. Run the script with an argument for the selected dataset (```books```, ```dvd```, ```electronics```, ```kitchen```).

    python blitzer.py books

You should see an output measuring RMSE with 5-fold cross-validation similar to this