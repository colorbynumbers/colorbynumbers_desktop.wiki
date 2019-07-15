# UI development with Qt for Python

The UI is implemented with Qt for Python. This is an abstraction layer for the Framework Qt that includes a UI toolkit.

## Designing the UI with the Qt Designer

Qt ships with the program called Designer.
There you can create your application design and save it as an .ui file.
This file is located in the project ```src/view/mainwindow.ui``` and can be opened by the Designer.
Designer is located in the ```bin``` folder of the Anaconda 3 directory. For example in MacOS you can find the Designer in  the directory ```/Users/<USER Name>/anaconda3/bin```.
For usage read the user manual of the Designer: [Qt Designer Manual](https://doc.qt.io/qt-5/qtdesigner-manual.html)

## Convert .ui file into Python Code

To convert the .ui-file created in Designer you can use the program ```pyuic5``` that is located in the ```bin``` folder of the Anaconda 3 directory.
So to convert the ui-file of the project to Python code and write it to a file use the command ```pyuic5 mainwindow.ui -o ui_mainwindow.py```.
For more info visit: [pyuic5](https://www.riverbankcomputing.com/static/Docs/PyQt5/designer.html#pyuic5)