[[Functional Requirements||Functional Requirements]]

## UC-1
**Related requirements:** REQ2    

**Initiating Actor:** User    

**Actor’s goal:** Get an error-message if the folder-structure doesn’t match the package structure    

**Preconditions:**     
 * User has a .beyond file open in the IDE.
 * The package declaration at the top of the file does not correspond to the folder structure where the file is located   

**Postconditions:**    
* A following error-message “ The folder-structure doesn’t match the package structure“ is displayed     

**Main scenario:**      
 * The package declaration is underlined in red and an exclamation mark is shown next to the line number
 * User hovers over the underlined text or the exclamation mark and is shown an error-message detailing the problem
 * User changes either the package declaration or the folder structure so they match

**Alternative scenario:**
* User does nothing and the problem remains


## UC-2
**Related requirements:** REQ7

**Initiating actor:** User

**Actor’s goal:** Pressing “tab” button increases the indentation level by 4 spaces.

**Preconditions:**
* User has a .beyond file open in the IDE.
* User has put the cursor in front of the line from where he wants to indent. 

**Postconditions:** 
* Cursor is moved by 4 spaces

**Main scenario:**
* User selects line
* User presses the "tab" button
* The indentation is increased by 4 spaces

**Alternative scenario:**
* User selects more than one line.
* User presses the “tab” button.
* The indentation on all the selected lines is increased by 4 spaces.


## UC-3
**Related requirements:** REQ8

**Initating actor:** User

**Actor’s goal:** Pressing “tab” + “ shift” buttons combination decreases the indentation level by 4 spaces.

**Preconditions:**
* User has a .beyond file open in the IDE.
* User has put the cursor in front of the line from where he wants to unindent. 
* User presses “tab” + “shift” buttons combination.

**Postconditions:** 
* Cursor and the following characters are moved towards the beginning of the line by 4 spaces

**Main scenario:** 
* User selects line
* User presses the “tab” + “shift” buttons combination.
* The indentation is decreased by 4 spaces

**Alternative scenario:**
* User selects more than one line.
* User presses the “tab” + “shift” buttons combination.
* The indentation on all the selected lines is decreased by 4 spaces.

## UC-4
**Related requirements:** REQ9

**Initiating Actor:** User

**Actor’s goal:** When insering “:::” at the begging of the line then the line should start with “::: “ instead of 4 spaces. 

**Preconditions:**
* User has a .beyond file open in the IDE.
* User has selected a line
* User inserts “:::” at the beggining of the line

**Postconditions:** 
* Line starts with “::: “.

**Main scenario:**
* User selects line
* User inserts “:::” at the beggining of the line.
* Line starts with “::: “ instead of “:::”

**Alternative scenario:**
* User selects line
* User inserts “:::” at the beggining of the line.
* Line starts with “:::“ 


## UC-5
**Related requirements:** REQ1

**Initiating Actor:** User

**Actor’s goal:** The IDE would work an be usable with Beyond language

**Participating Actors:** Server

**Preconditions:**
* The language processing server is be able to extract data from JSON files sent by the IDE.
* The server receives and send procedures calls using JSON locally trough a socket.
* The server sends an answer back to each request sent by the code editor.
* The JSON answer will contain discrepancies relative to the beyond language specifications to be read by the IDE.
* JSON follows the Language Server Protocol Specifications.

**Postconditions:** 
* The server communicates with the IDE and user can code in Beyond language in the IDE

**Main scenario:**
* User opens the IDE
* User can start writing code in the Beyond language and the IDE

**Alternative scenario:**
* User opens the IDE
* User can’t code in the Beyond, because Server and IDE can’t communicate with each other


## UC-6
**Related requirements:** REQ3

**Initiating Actor:** User

**Actor’s goal:** CRUD files with“beyond” extension

**Preconditions:**
* User opens the IDE
* User makes a new file in the IDE

**Postconditions:** 
* File with “beyond” extension is made, edited and deleted

**Main scenario:**
* User opens the IDE
* User clicks file->new file
* User click save and adds the file extension “beyond”
* User adds some code and saves
* On the project view user right clicks on the file name and clicks delete

**Alternative scenario:**
* User opens the IDE
* User can’t make/edit/delete a file with “beyond” extension


## UC-7
**Related requirements:** REQ4

**Initiating Actor:** User

**Actor’s goal:** Seeing identical content in IDE and other text editors if file has “.beyond” extension. 

**Preconditions:** 
* User has file with extension “.beyond”.
* User has another text editor. 
* User has file open in IDE.
* User has file open in text editor. 

**Postconditions:** 
* User sees identical content in IDE and in text editor.

**Main scenario:**
* User makes file with extension “.beyond”
* User opens the file in IDE. 
* User writes in the file.
* User saves the file. 
* User opens the file in another text editor.
* User sees identical content.

**Alternative scenario:** 
* User makes file with extension “.beyond”
* User opens the file in IDE. 
* User writes in the file.
* User saves the file. 
* User opens the file in another text editor.
* User doesn’t see identical content


## UC-8
**Related requirements:** REQ5

**Initiating Actor:** User

**Actor’s goal:** Have the support of the Beyond-package stucture for quickly navigating and managing the package-tree

**Preconditions:** 
* User has opened a Beyond package in the IDE

**Postconditions:** 
* User sees a visualization of the package-tree

**Main scenario:**
* User opens a Beyond package in the IDE
* User sees a visualization of the package-tree
* User can quickly navigate

**Alternative scenario:** 
* User opens a Beyond package in the IDE
* User sees wont see a visualization of the package-tree
* User can’t quickly navigate through the package tree


## UC-9
**Related requirements:** REQ5

**Initiating Actor:** User

**Actor’s goal:** Automatically creating and deleting the folders which are related to the package

**Preconditions:** 
* User has opened a Beyond package in the IDE

**Postconditions:** 
* User sees a visualization of the package-tree

**Main scenario:**
* User opens a Beyond package in the IDE
* User sees a visualization of the package-tree
* User deletes the package in the IDE
* The folders and files related to that package are not shown in the IDE and they are deleted from the users computer

**Alternative scenario:** 
* User opens a Beyond package in the IDE
* User sees a visualization of the package-tree
* User deletes the package in the IDE
* The folders and files related to that package are not shown in the IDE but they are not deleted from the users computer


## UC-10
**Related requirements:** REQ5

**Initiating Actor:** User

**Actor’s goal:** For preventing confusion between the files, the  “package *;” (where “*”is replaced with the package name) is  automatically added at the beginning on the each new file in the package

**Preconditions:** 
* User has opened a Beyond package in the IDE

**Postconditions:** 
* User sees a visualization of the package-tree

**Main scenario:**
* User opens a Beyond package in the IDE
* User adds new file to the package
* At the begging of the new file there is a “package *;”, where “*”is replaced with the package name
* User sees the new file in the package-tree

**Alternative scenario:** 
* User opens a Beyond package in the IDE
* User adds new file to the package
* At the begging of the new file there nothing
* User can’t see the new file in the package-tree


## UC-11
**Related requirements:** REQ6

**Initiating Actor:** User

**Actor’s goal:** To have a clear overview of the code predefined strings should be in different colours

**Preconditions:**
* User has opened a Beyond file in the IDE
* The file contains all the different predefined strings: reserved words, identifiers, numerical constants, string constants, field names, variables, classes, methods, quantum keywords.

**Postconditions:** 
* All the predefined strings have different colouring

**Main scenario:**
* User opens a Beyond file in the IDE with all the different predefined strings
* Reserved words are orange
* Identifiers are red
* Numerical constants are green
* String constants are light green
* Field names are pink
* Variables are yellow
* Classes are purple
* Methods are blue
* Quantum keywords are  light blue
* Other words are white

**Alternative scenario:**
* User opens a Beyond file in the IDE with all the different predefined strings
* All the text is white


## UC-12
**Related requirements:** REQ10

**Initiating Actor:** User

**Actor’s goal:** Software automatically matches the right number of spaces to mach the current identation level

**Preconditions:** 
* User opens the Beyond file

**Postconditions:** 
* The intention is right on every line

**Main scenario:**
* User clicks enter on an idented line
* The cursor on the next line has the identation that is needed by the syntax

**Alternative scenario:**
* User clicks enter on an idented line
* The cursor on the next line has random identation

## UC-13
**Related requirements:** REQ11

**Initiating Actor:** User

**Actor’s goal:** Software offers a dropdown with list of all the fields and methods that are accessible in the current scope

**Preconditions:** 
* User opens the Beyond package

**Postconditions:** 
* User can see and use only all the fields and methods that are accessible in the current scope

**Main scenario:**
* User types “.” after a class name
* User can see that all the built-in methods from the built-in class are present in the drop down list
* User can see that all the methods from that class that are in this project are present in the drop down list
* User can’t see any methods if the class is not a built-in class or a class in this project

**Alternative scenario:**
* User types “.” after a class name
* User can see all the the methods from a class that should not be visible
* User can’t see any methods from a class that should be visible


## UC-14
**Related requirements:** REQ12

**Initiating Actor:** User

**Actor’s goal:** Software offers a codecollapse for more readable code and faster navigation through the code

**Preconditions:** 
* User opens the Beyond file

**Postconditions:** 
* Parts of code are collapsed

**Main scenario:**
* User clicks on “ˇ” button next to the line number
* The method, if statement, loop etc is collapsed
* User clicks on “>” button next to the line number
* The method, if statement, loop etc is visible again

**Alternative scenario:**
* User clicks on “ˇ” button next to the line number
* The method, if statement, loop etc is collapsed
* User clicks on “>” button next to the line number
* The method, if statement, loop etc isn’t visible again)