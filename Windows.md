# Windows os commands
## Building Package
1. Create python environment 

A python environment can be created with the venv package through pip, it this tutorial recommends using conda. 
The conda software can be downloaded from their [distributor link](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).  Any of the provided installers will work for package development. 
With conda installed open the anaconda prompt. Change directory into the file directory where you want to store the repository for the package with the command cd. 

``` cd C:\\...<your file path> ```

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

3. Create package framework

The cookiecutter creates all the essential files on command based on the framework provided from molSSI labs.  The command below enables this. 

``` cookiecutter gh:molssi/cookiecutter-cms ```

4. Contributing meta data

The cookiecutter writes information to certain files based on the needs for the project.  This is outlines more in the MolSCI labs [README](https://github.com/MolSSI/cookiecutter-cms) file.  The software will prompt the user with 9 questions. 

>  [1/9] project_name (ProjectName): 

>  [2/9] repo_name (<YourProjectName>): 

>  [3/9] first_module_name (omds): 

>  [4/9] author_name (Your name (or your organization/company/team)): 

>  [5/9] author_email (Your email (or your organization/company/team)): 

>  [6/9] description (A short description of the project (less than one line).): 

>  [7/9] Select open_source_license

   > 1 - MIT

   > 2 - BSD-3-Clause

   > 3 - LGPLv3

   > 4 - Not Open Source

   > Choose from [1/2/3/4] (1): 

>  [8/9] Select dependency_source
    
>   1 - Prefer conda-forge with pip fallback

>   2 - Prefer default anaconda channel with pip fallback

>   3 - Dependencies from pip only (no conda) 

>   Choose from [1/2/3] (1): 

>  [9/9] Select include_ReadTheDocs

>   1 - y

>   2 - n

>   Choose from [1/2] (1):

>  [9/9] Select include_ReadTheDocs

>   1 - y

>   2 - n

>   Choose from [1/2] (1):

Once the metadata has been saved, then the skeleton files will be saved to the directory that you are in on the command line.  Git will also create a repository on GitHub if the name is available. 

The next steps listed are recommended but not required. 

To allow your package to be accessible from any directory on you computer, change into the file of your newly created package and use the following pip command.  This places the package in your python site-packages folder.

``` cd <your package name> ```

``` pip install -e . ```

Although a GitHub repository was created, it is not visible online. 

This can be achieved by going to the heading [Adding a local repository to GitHub using Git](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github#adding-a-local-repository-to-github-using-git) and following the directions provided.

## Deploying Package

1. Create conda environment in root directory of package

``` cd C:\\...\<your repository file> ```

``` conda create --name <your environment name> ```

``` conda activate <your environment name> ```

2. Make sure that twine, git, and pip are installed within the environment

Pip and Git and in the default conda package, so they will be in the environment already.  However, twine may need to be installed manually. 

``` py -m pip install build twine ``` 

3. Check the status of the package to make sure that the local repository matches the corresponding repository on GitHub.

``` git status ``` 

4. Tag the version according to [semantic versioning](https://semver.org/) conventions

``` git tag <version number> ``` 

5. Build the package using pip by creating tar.br and .whl files

``` pip install build ```

``` py -m build ``` 

6. Create TestPyPi account and API code

[TestPyPi](https://test.pypi.org/) is a website that allows package distribution and testing without impacting the main python package index. This account also provides API keys that enable package upload from the command line.  First, create an account. It will require two factor authentication. Then, navigate to account settings and click "add API token."  The provided API token is to be used as your password in the command line.  The username catagory is "__ token __".

7. Use twine and passcode to upload package to TestPyPi

``` py -m twine upload -r testpypi -u __token__ -p <API token> dist/* ```

The provided link is where your package is available for distribution


