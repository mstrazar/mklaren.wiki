To reproduce experiments in the Mklaren article the appropriate scripts are provided in the directory ```./examples```.

_M. Stražar and T. Curk, “Learning the kernel matrix via predictive low-rank approximations,” arXiv Prepr. arXiv1601.04366, 2016._

### Requirements
To run experiments, the `mklaren` module has to be installed and in scope of the active Python 2 environment.
Requirements stated in the `requirements.txt` file shall be installed.

The following R packages are required to run post-processing scripts.

    require(xtable)
    require(scmamp)
    ...


### Comparison of low-rank approximations

The results in Section 4.5 were performed on 28 public regression datasets and can be found in `examples/low_rank/`. Run the script with an argument for the selected dataset (```abalone```, ```diabetes```, ```dee```, ...).

The complete list of datasets can be printed with 

    python low_rank.py --help

Processing of individual datasets is run via a `python` command.

    python low_rank.py diabetes results/

You should see an output measuring RMSE with 5-fold cross-validation similar to this:

    dataset,n,method,rank,erank,eff.rank,iteration,lambda,gmin,gmax,p,evar_tr,evar,time,RMSE_tr,RMSE_va,RMSE,best
    diabetes,43,CSI,2,2,2,0,10,0.015625,8,10,0.36425818138224,0.3205979...
    diabetes,43,Nystrom,2,2,2,0,10,0.015625,8,10,0.305648575196635,-0.0...
    diabetes,43,L2KRR,2,2,2,0,10,0.015625,8,10,0.689313361804504,0.5381...
    diabetes,43,ICD,2,2,2,0,10,0.015625,8,10,0.0374683279270898,0.05776...
    diabetes,43,RFF,2,2,2,0,10,0.015625,8,10,0.0289909210718003,0.01970...
    diabetes,43,Mklaren,2,2,2,0,10,0.015625,8,10,0.12813086956835,0.159...
    diabetes,43,uniform,2,2,2,0,10,0.015625,8,10,0.638457995401413,0.51...
    ...

Experiments on multiple datasets can be run in parallel subject to computational resources. The resulting CSV tables
should be merged manually. The results on all datasets are provided in `results_all.csv.gz`. Post-processing is run with R, using the following command. The LaTeX table and CD plots will be stored in the `output` directory.

    Rscript low_rank.R -i results/results_all.csv.gz -o output/


### Sentiment analysis (text mining regression)

The results in Section 4.6 were obtained on the Blitzer sentiment analysis (text mining regression) dataset and are found in `examples/blitzer_sentiment/`. Run the script with an argument for the selected dataset (```books```, ```dvd```, ```electronics```, ```kitchen```).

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