To reproduce experiments in the Mklaren article the appropriate scripts are provided in the directory ```./examples```.
The descriptions below are necessarily brief. All experimental details, decisions and comments on the results can be found in the article, in the corresponding sections.

_M. Stražar and T. Curk, “Approximate multiple kernel learning with least-angle regression,”_ (in review)

### Requirements
To run experiments, the `mklaren` module has to be installed and in scope of the active Python 2 environment.
Requirements stated in files `requirements.txt` and `requirements-examples.txt` shall be installed. On Unix systems:
    
    git clone https://github.com/mstrazar/mklaren
    cd mklaren
    pip install -r requirements.txt
    pip install -r requirements-examples.txt


Each experiment can be run from its corresponding directory as a working directory. Additional scripts ( contained in `datasets` and `examples` modules), not part of the core `mklaren` module shall be included into the Python environment.

    cd mklaren/examples/energy/  # Go to experiment directory
    export PYTHONPATH=../..      # (Unix)  
    PYTHONPATH=../..             # (Windows)  

Post-processing and statistical analysis of results is done R. The following R packages are required to run post-processing scripts.

    require(ggplot2)
    require(optparse)
    require(scmamp)
    require(xtable)

R Session Info: 

    R version 3.3.2 (2016-10-31)
    Platform: x86_64-apple-darwin13.4.0 (64-bit)
    Running under: OS X El Capitan 10.11.6


Each experimental script can be modified to change various hard-coded hyperparameters.


### Modeling one-dimensional functions
The results in Section 4.3 were performed on time series datasets on home appliances energy prediction. The scripts can be found in `examples/energy/`. The script is passed with an argument for the selected dataset (T1-T9) and 
the kernel function (`exponential`, `matern` or `periodic`).

    python energy.py T1 exponential results/

The output is a CSV table with mean-squared errors (MSE) for different settings of rank, regularization parameter (`lambda`) and low-rank kernel approximation method. The plots of individual models fits (see the Mklaren article) are stored in directory with details, `results/_T1/`. 

    experiment,signal,tsi,method,mse_val,mse_f,mse_y,rank,lbd,n,time
    exponential,T1,1,Mklaren,2.5414408270725439,0,2.5288657962200753,7,0,gamma,0.7249140739440918
    exponential,T1,1,CSI,7.0461304096079864,0,7.0481581403275486,7,0,gamma,0.6393160820007324
    exponential,T1,1,FITC,3.0336717178747628,0,2.8426871886974627,7,0,gamma,2.1077229976654053
    exponential,T1,1,Nystrom,7.4841673517155751,0,8.98348994241538,7,0,gamma,0.035633087158203125
    exponential,T1,1,ICD,5.8362577066968795,0,5.8127595987817173,7,0,gamma,0.2601490020751953
    exponential,T1,1,RFF,1.5297946078373701,0,2.5954923442916717,7,0,gamma,0.0035300254821777344
    exponential,T1,2,Mklaren,1.8064605007758654,0,1.7928155313349954,7,0,gamma,0.7856190204620361
    ...

Experiments on multiple datasets and kernels can be run in parallel subject to computational resources. The resulting CSV tables should be merged manually. The results on all datasets are readily provided in e.g. `results/exponential_merged.csv`. Post-processing is run with R, using the following command. The LaTeX tables, CD plots and boxplots will be stored in the `output` directory.

    Rscript energy.R -i results/exponential_merged.csv -o output/exponential/

Similarly, the extrapolation experiment can be run with 

    python energy-extrapolate.py T1 results/

and the postprocessing with

    Rscript energy-extrapolate.R -i results/extrapolate-merged.csv -o output/extrapolate/


### Non-numerical input data: regression with strings

The results in Section 4.4 are based on experiments using the Spectrum kernels (Sonnenburg, 2006).

#### Synthetic data

Experiments with string kernels are first performed on synthetic data, where functions are sampled from a degenerate Gaussian Process with a covariance structure based on string kernels. The scripts are found in `examples/strings/`. 

     python string_regr.py results/

The results are a CSV table, with mean-squared error (MSE) for different methods and regularization parameters `lambda`. 
The plots of individual models fits (see the Mklaren article) are stored in directory with details, `results/_details/`.

The CD plots are generated with the following R command:

     Rscript string_regr.R -i results/results_all.csv -o output/


#### Protein-RNA binding affinity prediction

To evaluate prediction of RNA-binding protein (RBP) binding affinity towards RNA sequences (Kazan 2010), we designed an experiment with string kernels. The scripts are found in `examples/rnacontext/`. To see available options, run

    python rnacontext_regr.py --help

The provided arguments are the dataset and the output directory. The following example command runs the evaluation on the Set A of sequences and the FUSIP protein. 

    python rnacontext_regr.py Fusip_data_bruijn_A.txt.gz results/

The output is a CSV table with mean-squared errors (MSE) for different settings of regularization parameter (`lambda`) and low-rank kernel approximation method. The plots of individual models fits (see the Mklaren article) are stored in directory with details, `results/_Fusip_data_bruijn_A.txt.gz/`. 

    "dataset","n","L","kernels","method","rank","iteration","lambda","pivots","time","evar_tr","evar_va","evar","mse"
    "Fusip_data_bruijn_A.txt.gz",31300,38,"1spectrum","Mklaren",10,0,0,"3,2,2,3,4,3,3,4,
    "Fusip_data_bruijn_A.txt.gz",31300,38,"1spectrum","CSI",10,0,0,"",3.93635392189026,0
    "Fusip_data_bruijn_A.txt.gz",31300,38,"1spectrum","Nystrom",10,0,0,"",0.011273145675
    "Fusip_data_bruijn_A.txt.gz",31300,38,"1spectrum","ICD",10,0,0,"",0.0191080570220947
    "Fusip_data_bruijn_B.txt.gz",31148,38,"1spectrum","Mklaren",10,0,0,"4,3,2,2,2,1,2,2,
    "Fusip_data_bruijn_B.txt.gz",31148,38,"1spectrum","CSI",10,0,0,"",3.4734890460968,0.
    "Fusip_data_bruijn_B.txt.gz",31148,38,"1spectrum","Nystrom",10,0,0,"",0.015452146530
    "Fusip_data_bruijn_B.txt.gz",31148,38,"1spectrum","ICD",10,0,0,"",0.034771919250488

Experiments on multiple datasets can be run in parallel subject to computational resources. The resulting CSV tables should be merged manually. The results on all datasets are readily provided in e.g. `results/merged.csv`. Post-processing is run with R, using the following command. The LaTeX tables and CD plots and can be stored in the `output` directory.

    Rscript rnacontext_regr.R -i results/merged.csv.gz -o output/


### Savings due to low-rank approximation

The results in Section 4.5 were performed on 28 public regression datasets and can be found in `examples/low_rank/`. Run the script with an argument for the selected dataset (```abalone```, ```diabetes```, ```dee```, ...).

The complete list of datasets can be printed with 

    python low_rank.py --help

Processing of individual datasets is run using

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


### Multiple kernel learning and interpretability

The results in Section 4.6 were obtained on the Blitzer sentiment analysis (text mining regression) dataset and are found in `examples/blitzer_sentiment/`. Run the script with an argument for the selected dataset (```books```, ```dvd```, ```electronics```, ```kitchen```).

    python blitzer_sentiment.py books results/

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

### Empirical execution times

The timing experiments in Section 4.7 are provided in directory `examples/timing/`. Each method is run with a defined time budget (default: 3600 seconds). The only argument to the script is the output directory. *Warning*: _This script is memory consuming by design, as the whole kernel matrices are computed. Modify the `n_range` variable when running with low memory resources to limit the number of data points._

    python snr_timing.py results/

The results are a CSV table with timings and a log-log plot of number of data points versus time (in minutes). 

    kernel,d,n,p,method,lambda,rank,limit,time
    exponential_kernel,100,100,1,Mklaren,0.1,5,3600,0.04256701469421387
    exponential_kernel,100,100,1,CSI,0.1,5,3600,0.2983720302581787
    exponential_kernel,100,100,1,alignfc,0.1,5,3600,0.19169187545776367
    exponential_kernel,100,100,1,FITC,0.1,5,3600,0.4798319339752197
    exponential_kernel,100,100,1,align,0.1,5,3600,0.0868840217590332
    exponential_kernel,100,100,1,Nystrom,0.1,5,3600,0.023808956146240234
    ...

The table of measurements can be post-processed to create LaTeX tables with varying number of data points ...

    Rscript snr_timing_num_data.R -i results/results_n.csv -o output/ 

... or kernels:

    Rscript snr_timing_num_kernels.R -i results/results_p.csv -o output/


### Robust selection of inducing points

Reproduces experiments from Section 4.2 found in directory `examples/inducing_points/`. The purpose of this comparison is to evaluate the distributions used to select the inducing points by low-rank kernel matrix approximations.

The script is run with the output directory as a sole parameter:

    python inducing_points.py results/
  
The resulting CSV table stores the KL-divergence between the sampled inducing points and the true distribution (known by virtue of synthetic data).

    method,noise.model,sampling.model,n,rank,lbd,gamma,total.variation,kl.divergence
    Mklaren,fixed,uniform,100,3,0,0.1,0.72249999999999992,0.38308688352590076
    CSI,fixed,uniform,100,3,0,0.1,0.93076923076923079,0.86943354899479963
    ICD,fixed,uniform,100,3,0,0.1,1.7102272727272727,2.4059658309881908
    Nystrom,fixed,uniform,100,3,0,0.1,1.0803571428571428,1.4447494017033014
    FITC,fixed,uniform,100,3,0,0.1,0.66666666666666685,0.45037229614968943
    Mklaren,fixed,biased,100,3,0,0.1,0.99711538461538463,1.8403867100011482
    CSI,fixed,biased,100,3,0,0.1,1.2500000000000002,1.2944718258431482
    ICD,fixed,biased,100,3,0,0.1,1.7215909090909092,2.848862552574249
    ...

The true and the sampled inducing points are stored as text files.

    actives_method-True_noise-increasing_sampling-uniform_n-100_rank-3_lbd-0.000_gamma-0.100.txt
    actives_method-True_noise-increasing_sampling-uniform_n-100_rank-3_lbd-0.000_gamma-0.300.txt
    actives_method-True_noise-increasing_sampling-uniform_n-100_rank-3_lbd-0.000_gamma-1.000.txt
    actives_method-True_noise-increasing_sampling-uniform_n-100_rank-3_lbd-0.000_gamma-3.000.txt
    ...

Call the R script to make a further comparison of inducing point location distributions (via Kolmogorov-Smirnoff test)
and store LaTeX tables.

    Rscript inducing_points.R -i results/results.csv -a results/_inducing_points/ -o output/

Furthermore, sample paths can be drawn for sample degenerate Gaussian Processes. This way, we compare the distribution and the order of first three inducing points selected by Mklaren and CSI. 

    python sample_paths.py output/


## References

_S. Sonnenburg, G. Rätsch, B. Schölkopf, in International Conference on Machine learning (ICML) (2005), pp. 848–855._

_H. Kazan, D. Ray, E. T. Chan, T. R. Hughes, Q. Morris, RNAcontext: a new method for learning the sequence and structure binding preferences of RNA-binding proteins. PLoS Comput. Biol. 6, e1000832 (2010)._