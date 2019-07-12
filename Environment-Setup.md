# Environment Setup

To get into development quickly you should use anaconda and an virtual environment with python.

## Install Anaconda

First of all you need to have anaconda installed on your machine. [Anaconda Download Page](https://www.anaconda.com/distribution/)

## Import environment.yml

To setup a virtual environment suited for the project you can simply import the environment.yml in the **Anaconda -Navigator** or you navigate with the console of your choice to the root of the project and run the command ```conda env create -f environment.yml```. Your newly created virtual environment has the name *cbn*.

**Tip** To activate the environment in the console use the command ```conda activate cbn``` in Windows or ```source activate cbn``` in Linux or MacOS.

## Set Virtual Environment in Pycharm

To use the created virtual environment named *cbn* in the IDE PyCharm you need to set the interpreter to the directory of your environment in the preferences.
![Screenshot 2019-07-12 12 37 33](https://user-images.githubusercontent.com/18575159/61126973-33183500-a4ae-11e9-84c4-8a146d178a33.png)

To do that you need to click on the gear, then on ```Add...``` and choose ```Existing environment``` 
![Screenshot 2019-07-12 12 35 35](https://user-images.githubusercontent.com/18575159/61127133-acb02300-a4ae-11e9-93bf-e91c33587974.png)

Then to set the path to the interpreter you have to click on the Tool-Button ```...``` and navigate to the interpreter ```python```. Select the interpreter ```python``` and click ok.
![Screenshot 2019-07-12 12 35 25](https://user-images.githubusercontent.com/18575159/61127456-9f476880-a4af-11e9-8d51-eca9591803f0.png)



