# Creating environment for the first session 

We will create a new conda environment using the following command 

`conda create -y --name ai.fun `

Using the newly created environment 

`conda activate ai.fun `

Install packages 

`conda install -y flask flask-cors requests `

Install Jupyter lab 

`conda install -y jupyterlab`

Install openai - either run pip or conda 
Pip:

   `pip install openai `

Conda:

   ` conda install -c conda-forge openai`


# Creating environment using the yaml file 

The following steps are for using the environment file. You do not need to follow these steps if you have already manually created an environment and have installed dependencies by following steps in the previous section. 

## Steps 
In general, you can create a conda environment from an yaml ```environment.yaml``` file using the following command :
 
`conda env create -f environment.yaml ` 

For this project, the environment information is kept in ```environment.dev.yaml``` . 

Create a project folder  and then follow these steps: 

* Download [environment.dev.yaml](https://raw.githubusercontent.com/abhijat01/kids.ai.fun.aa/main/environment.dev.yaml) file and save it in your project folder (top level). 
* Start the Anaconda prompt and change directory to the project folder where you have downloaded this file 
* Run the following command:  
`conda env create -f environment.dev.yaml`


Refer to [Managing Environments](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) for learning more on managing environments. 