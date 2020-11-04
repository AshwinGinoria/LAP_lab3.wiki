# Application Design
The application should have a clean and intuitive GUI with single click execution of all functionality mentioned in the [Requirements Wiki](https://github.com/AshwinGinoria.LAP_lab3/wiki/Requirements). It should take a main input file and a keyword file(optional) as input and show the results of the required operations in the GUI itself. Main input file can be any text file while the keyword file must have one keyword per line.

## Technologies to be used
The app runs on Python3 with PyQt5 for the GUI.

### Python Modules to be used:
* nltk(Natural Language Toolkit): for processing the text file and ignoring the common words.
* numpy: for manipulating the word lists and values.
* matplotlib: creating the histogram of the word counts
* PyQt5: For creating the Graphical User Interface
* wordcloud: creating the word cloud which provides a pictorial approximation of the occurrence of words

Checkout the [contribution wiki](https://github.com/AshwinGinoria/LAP_lab3/wiki/How-to-Contribute) for a guide on how to setup the development environment.

### Data Structures to be used:
* Dictionary: For keeping the special keywords and their counts and their fast retrieval. Time Complexity: O(1) 
* Lists: Used for storing the strings and values in various helper functions. Time Complexity: O(n)

## Code Structure
 The Code must be divided into 3 scripts
* app.pyw : This script should create the object of the main UI class and run the application. This will be the entry-point of the application (It's standard to keep the Entry-Point to an application in a separate script.
* helpers.py : This script should have the backend workings of all the functionalities provided by are application. 
* MainWindow.py : This script will have all the UI elements of the Application.
