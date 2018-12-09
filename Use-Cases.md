[[Functional Requirements|Functional Requirements]]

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

**Actor’s goal:** When insering “:::” at the begging of the line then the line should start with “ :::“ instead of 4 spaces. 

**Preconditions:**
* User has a .beyond file open in the IDE.
* User has selected a line
* User inserts “:::” at the beggining of the line

**Postconditions:** 
* Line starts with “ :::“.

**Main scenario:**
* User selects line
* User inserts “:::” at the beggining of the line.
* Line starts with “ :::“ instead of “:::”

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
* User has file open in text editor(Notepad, Notepad++, VisualStudio, WordPad, Microsoft Word) 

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
* The file contains all the different predefined keywords: keywords special to Beyond, keywords that exist in Java and Beyond.

**Postconditions:** 
* All the predefined strings have different colouring

**Main scenario:**
* User opens a Beyond file in the IDE with all the different predefined strings
* keyword 'class' and access/resdiction modifiers(public, private, protected, final etc), return keyword are purple
* 'if', 'else', cycle keywords are purple
* class name and types are dark orange
* method name is blue
* variable name is bright orange
* string is green
* numerical value is brown
* other text is black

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
* The method, if statement, loop etc isn’t visible again


## UC-15
**Related requirements:** REQ13

**Initiating Actor:** User

**Actor’s goal:** Jump to the class/methods/fields implementation class by clicking on method(etc) + pressing "CTRL"

**Preconditions:**
* User opens the Beyond file in the IDE
* In the file there is a method/field/class that is implemented in another file

**Postconditions:**
* User is redirected to the method/field/class implementation class

**Main scenario:**
* User clicks with cursor on the mehtod (etc) + presses "CTRL" button at the same time
* In the new tab the class opens where the method (user clicked on) has been implemented

**Alternative scenario:**
* User clicks with cursor on the mehtod (etc) + presses "CTRL" button at the same time
* Nothing happens


## UC-16
**Related requirements:** REQ24

**Initiating Actor:** User

**Actor’s goal:** Typing a beginning of a word will give me suggestions about built-in and already defined methods, classes, variables and reserved words of the Beyond-language. 

**Preconditions:** 
* User has the .beyond file open in the IDE.
* User starts typing.
* Postconditions: Software suggests different possibilities to end the word.

**Main scenario:**
* User starts typing a beginning of a word.
* Software suggests a list of multiple ways to end the word. (In the list there are: built-in classes, methods, variables and reserved words)
* User selects which method, class, variable, reserved word he meant to type. 
* Word is completed by auto-completion.

**Alternative scenario:**
* User starts typing a beginning of a word.
* Software suggests multiple ways to end the word.
* User doesn’t find desired method, class, variable or reserved word he wanted to type. 
* User types the whole word by himself. 


## UC-17
**Related requirements:** REQ15

**Initiating Actor:** User

**Actor’s goal:** In case of  mismatching constexpr-data with fridge-data I want software to detect it and display error after running the code.

**Preconditions:**
* User has .beyond file open in the IDE.

**Postconditions:**
* Software displays error “Type mismatch: cannot convert from constexpr to fridge”.

**Main scenario:**
* User writes code that includes constexpr-data and fridge-data.
* User matches constexpr-data with fridge-data.
* User runs the code.
* User gets error “Type mismatch: cannot convert from constexpr to fridge”

**Alternative scenario:**
* User writes code that includes constexpr-data and fridge-data.
* User matches constexpr-data with fridge-data.
* User runs the code.
* User does not get an error or gets an error what doesn’t describe where and what is wrong


## UC-18
**Related requirements:** REQ16

**Inititating Actor:** User

**Actor’s goal:** Creating new file will automatically name the class in this file the same name as the file. 

**Preconditions:**
* User creates new Beyond file in the IDE.

**Postconditions:** 
* File has automatically created class that has the same name as file. 

**Main scenario:**
* User names the code file.
* Class with same name is created.
* User starts to write code.

**Alternative scenario:**
* User names the code file.
* Class with same name is not created.


## UC-19
**Related requirements:** REQ17

**Inititating Actor:** User

**Actor’s goal:** In case of mismatch between the file name and class name user will get an error message

**Preconditions:**
* User opens Beyond file in the IDE.

**Postconditions:** 
* User gets an error message: “File and class name have to be the same”

**Main scenario:**
* User changes the class/file name
* User gets an error message “File and class name have to be the same”

**Alternative scenario:**
* User changes the class/file name
* User doesn’t get an error
* User runs the code 
* The code will not run and the user does not get any message why


## UC-20
**Related requirements:** REQ18

**Initiating Actor:** User

**Actor’s goal:** Right-clicking on the method and selecting find all will give a list of all the classes where the method is used or implemented and user can jump to these classes and methods. 

**Preconditions:**
* User has a many Beyond files with code
* User has one method in multiple classes.

**Postconditions:**
* User is given a list of all the classes where the method is used or implemented and user select one and is then redirected to the selected one.

**Main scenario:**
* User right-clicks on the method in one class.
* User selects from drop down menu “find all”.
* User sees a list of all the classes where the method is used or implemented. 
* User selects which class he wants to jump to. 

**Alternative scenario:**
* User right-clicks on the method in one class.
* User selects from drop down menu “find all”.
* User cant see a list of classes where the method is used or user cant jump to the classes and methods


## UC-21
**Related requirements:** REQ19

**Initiating Actor:** User

**Actor’s goal:** Creating new file will automatically fill the file with a class definition and and empty constructor. 

**Preconditions:** 
* User creates new .beyond file in the IDE.

**Postconditions:** 
* Class definition and an empty constructor is automatically added by the IDE.

**Main scenario:** 
* The IDE adds a class definition and an empty constructor to the file.
* User can start writing code.

**Alternative scenario:** 
* The IDE does nothing
* User has to write the class  definition and constructor by himself


## UC-22
**Related requirements:** REQ20

**Initiating Actor:** User

**Actor’s goal:** Refactor code quickly

**Preconditions:**
* User opens a Beyond file in the IDE
* The file has some Beyond code in it

**Postconditions:**
* Code is refactored quickly and nothing is missed

**Main scenario:**
* User clicks on "Find" on the toolbar
* User selects "Find in project"
* In "Find in project" field user types old variable (or method etc) name
* User clicks "Find all" button
* User types what it has to be replaced by into the "Replace all" field
* Old variable (etc) name is replaced by new one at all of the places

**Alternative scenario:**
* User click refactor button
* User types old variable (or method etc) name
* User types what it has to be replaced by
* Old variable (etc) name is replaced by new one at only some of the places


## UC-23
**Related requirements:** REQ21

**Initiating Actor:** User

**Actor’s goal:** Clicking on a built-in class/method will show me its documentation.

**Preconditions:**
* User has .beyond file open in the IDE.
* File has atleast one built-in class/method.

**Postconditions:**
* Documentation of desired built-in class or method will be shown.

**Main scenario:**
* User decides of which built-in class or method documentation he wants to see.
* User clicks on selected built-in class or method.
* Documentation of selected built-in class or method is shown. 

**Alternative scenario:**
* User decides of which built-in class or method documentation he wants to see.
* User clicks on selected built-in class or method.
* Documentation of selected built-in class or method is not shown or is shown incorrectly. 

## UC-24
**Related requirements:** REQ22

**Initiating Actor:** User

**Actor’s goal:** Software catches and informs about syntax errors. 

**Preconditions:**
* User has .beyond file open in the IDE.
* In file there are some syntax errors (_syntax error means: missing ", (, ), {, }, [, ] or '_)

**Postconditions:**
* Syntax errors are are catched and have a red underline

**Main scenario:**
* Previously made syntax error have red underline
* User does another syntax error
* Application automatically detects the mistake and the syntax error has a red underline

**Alternative scenario:**
* Syntax errors don't have a red underline
* User does another syntax error
* Mistakes aren't detected automatically

## UC-25
**Related requirements:** REQ23

**Initiating Actor:** User

**Actor’s goal:** Software checks type errors 

**Preconditions:**
* User has .beyond file open in the IDE.
* In file there are some type errors (nullpointer and runtime errors)

**Postconditions:**
* Type errors are are visible, they have a red underline and a message what says type error.

**Main scenario:**
* User does a type error in the .beyond file
* Application automatically detects the mistake and the type error has a red underline and a message: "Type error!"

**Alternative scenario:**
* User does a type error in the .beyond file
* Application doesn't detect that a type error has been made.

## UC-26
**Related requirements:** REQ14

**Initiating Actor:** User

**Actor’s goal:** Typing a beginning of a word will give me suggestions about already used word in the file

**Preconditions:** 
* User has the .beyond file open in the IDE.
* User starts typing.
* Postconditions: Software suggests different possibilities to end the word.

**Main scenario:**
* User starts typing a beginning of a word.
* Software suggests a list of multiple ways to end the word. (In the list there are: wirds that have been used in the file)
* User selects from the drop down menu which word he ment to write. 
* Word is completed by auto-completion.

**Alternative scenario:**
* User starts typing a beginning of a word.
* Software suggests multiple ways to end the word.
* User doesn’t find desired method, class, variable or reserved word he wanted to type. 
* User types the whole word by himself. 