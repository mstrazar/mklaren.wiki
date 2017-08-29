To reproduce experiments in the Mklaren article the appropriate scripts are provided in the directory ```./examples```.

_M. Stražar and T. Curk, “Learning the kernel matrix via predictive low-rank approximations,” arXiv Prepr. arXiv1601.04366, 2016._


### Comparison of low-rank approximations

The results in Table 1 and Table 2 were perfomred on standard regression datasets. Run the script with an argument for the selected dataset (```diabetes```, ```abalone```, ```comp```, ```bank```, ```pumadyn```, ```kin```).

    python delve_regression.py diabetes results/

The complete list of datasets can be printed with 

    python delve_regression.py --help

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

Post-processing can be run with R, using the following command. The LaTeX table and boxplots will be stored in the `output` directory.

    Rscript delve_regression.R -i results/diabetes.csv -o output/

### Sentiment analysis (text mining regression)

The results in Section 4.6 were obtained on the Blitzer sentiment analysis (text mining regression) dataset. Run the script with an argument for the selected dataset (```books```, ```dvd```, ```electronics```, ```kitchen```).

    python blitzer.py books results/

The results of 5-fold cross-validation for a different setting of `rank` and `lambda` (L2 regularization parameter) will be stored in the `results/books.csv` in the following format:
  
    dataset,method,rank,iteration,lambda,RMSE
    books,align,10,0,10,1.52067410172242
    books,alignf,10,0,10,1.5095653902594
    books,alignfc,10,0,1,1.49854135499744
    books,uniform,10,0,100,1.56790021241444
    books,Mklaren,10,3,0.01,1.46381835248403
    ...

Post-processing can be run with R, using the following command. The LaTeX table and boxplots will be stored in the `output` directory.

    Rscript blitzer_sentiment.R -i results/books.csv -o output/