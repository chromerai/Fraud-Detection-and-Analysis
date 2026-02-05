This folder consists of in total four files. 
```
Readme.md, 
environment.yml, 
ataAnalysis.ipynb, 
FraudDetector.ipynb
```
The two `.ipynb` notebooks: `DataAnalysis.ipynb` and `FraudDetector.ipynb`contain all the code and work done as part of this challenge. The code is in Python Language.

The `environment.yml` file contains the conda environment in which this work was done.

Before running any of the files:  In your terminal/command line, first load the `environment.yml` file to properly create the environment required to run all the parts of this work.

In order to create the environment, first make sure you have Conda package and environment manager

Then on the terminal, check your current environment, through:
    ```
    conda env list
    ```

Then, make sure you are have the `environment.yml` in your current directory,

Finally, type in the following command to create the conda environment: 
    ```
    conda env create -f environment.yml
    ```

After the installation is complete, activate the environment:
    ```
    conda activate <env-name>
    ```

Now you are set and can now proceed to work with these notebooks, So as mentioned above, this folder contains two notebooks:

1. DataAnalysis.ipynb: This notebook contains code for:
    - Question 1: Load
    - Question 2: Plot
    - Question 3: Data Wrangling - Duplicate Transactions.
    - This notebook also saves a **cleaned** version of the data in `cleaned_transactions.csv` which will be created upon running the notebook.

2. FraudDetector.ipynb: This notebook comtains the code for Question 4: model

**Note: Add the transactions.txt data in the same folder that contains these notebooks as they assume the data to be in the same folder!**

Finally, the comments, markdown cells provide information about the process followed, hypothesis and observations made. Also contain key takeaways and notes!


