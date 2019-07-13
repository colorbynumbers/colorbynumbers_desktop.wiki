# Architecture

The program uses the common ```MVC``` architecture model.
This architecture separates the program in three components view, controller, model.
The program flow should only go from ```view``` -> ```controller``` -> ```model```.
Updating the view happens with the ```Observer-Pattern```.

## Model

The ```model``` layer contains custom data types, database operations and the business-logic of the program.

## View

The ```view``` layer contains all the UI related components.

## Controller

The ```controller``` layer acts as a communication layer between the ```view``` and the ```model```.