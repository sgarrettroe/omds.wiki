# Windows os commands
## Building Package
1. Create python environment 
A python environment can be created with the venv package through pip, it this tutorial recommends using conda. 
The conda software can be downloaded from their [distributor link](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).  Any of the provided installers will work for package development. 
With conda installed open the anaconda prompt. Change directory into the repository where the file is kept with the command cd. 

``` cd C:\\...\<your repository file> ```

The default environment is the base environment.  However, a new environment needs to be created.  It can be created with the command below. 

``` conda create --name <your environment name> ```

The software will then double check with the creation process by asking to proceed. Entering y completes the creation of the environment.
 
``` proceed? [y/n] ``` 

The environment is then activated with the below command. 

``` conda activate <your environment name> ```

2. Install necessary packages 
In order for the cookiecutter provided from molSSI labs to run properly, the required packages need to be installed.  These packages are git and cookiecutter.  

The cookiecutter package is available from the conda-forge channel, so the command shown below is used to install the cookiecutter. 

``` conda install -c conda-forge cookiecutter ```


## Publishing Package