# Environment Setup

To get into development quickly you should use anaconda and an virtual environment with python.

## Install Anaconda

First of all you need to have anaconda installed on your machine. [Anaconda Download Page](https://www.anaconda.com/distribution/)

## Import environment.yml

To setup a virtual environment suited for the project you can simply import the environment.yml in the **Anaconda -Navigator** or you navigate with the console of your choice to the root of the project and run the command ```conda env create -f environment.yml```. Your newly created virtual environment has the name *cbn*.

**Tip** To activate the environment in the console use the command ```conda activate cbn``` in Windows or ```source activate cbn``` in Linux or MacOS.

## Set Virtual Environment in Pycharm

To use the created virtual environment named *cbn* in the IDE PyCharm you need to set the interpreter to the directory of your environment.