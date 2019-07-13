# Setup IDE PyCharm

It is advisable to use the IDE PyCharm for development. It has a rich feature set for searching, debugging, managing your git etc.

## Install IDE PyCharm
As a student you can get PyCharm for free if you apply for it or you can use the free community version.
[Download PyCharm](https://www.jetbrains.com/pycharm/download/#section=mac)
and follow the install instructions. 

## Clone project
First you have to clone the project to your local machine.
Preferably you should use SSH for handling authentication.
To setup your ```GitLab``` or ```Github``` Account to use SSH for authentication, please follow these instructions:
[Add SSH Key to Github Account](https://help.github.com/en/enterprise/2.15/user/articles/adding-a-new-ssh-key-to-your-github-account)
or [Gitlab and SSH.](https://docs.gitlab.com/ee/ssh/)

Get the URL of the repository in the ```Code``` section of the repository. Click on ```Clone or download``` and then on the Clipboard-Button to copy the URL to the clipboard.
![Screenshot 2019-07-12 15 06 27](https://user-images.githubusercontent.com/18575159/61130943-2dbfe800-a4b8-11e9-86db-c10afa5fef3a.png)

Then navigate with the console of your choice to the directory where you want to clone the repository. Use the command ```git clone <paste URL of git repository here>```. Done. The project is cloned to your local machine.

## Open project

To import the project into the PyCharm IDE you just need to click ```Open``` on the start screen.
![Screenshot 2019-07-12 17 19 59](https://user-images.githubusercontent.com/18575159/61173809-b6ae5080-a598-11e9-995c-6a026128a3fd.png)
Then navigate to your project and select the root of the project and click ```Open```.
![Screenshot 2019-07-12 17 20 50](https://user-images.githubusercontent.com/18575159/61173845-1e649b80-a599-11e9-9427-d2cd3a6e0b93.png)

## Set source root

Your project is already ready to run but your IDE can't resolve the imports of your project.
To solve that you need to go the<br>preferences -> project structure and select the ```src``` folder and click on ```Sources```, then ```Apply``` and ```Ok```.
![Screenshot 2019-07-12 17 52 10](https://user-images.githubusercontent.com/18575159/61173912-c4180a80-a599-11e9-84a8-0481cbcd0a90.png)

## Run project

To run your project in PyCharm do a right-click on the ```ColorByNumber.py``` file in the ```Project``` browser and click on ```Run 'ColorByNumber'```.
![Screenshot 2019-07-13 18 24 33](https://user-images.githubusercontent.com/18575159/61174122-4a355080-a59c-11e9-9718-8988127dbda0.png)
