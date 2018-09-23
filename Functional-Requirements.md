P1 - high prioroty
P5 - low priority

## Language server related requirements
1. As a user i want to be able to use advanced functionalities provided by the language server in a transparent way, witch means :     
    * The language processing server must be able to extract data from JSON files sent by the IDE.
    * Must be able to receive and send procedure calls using JSON locally trough a socket.
    * Must send an answer back to each request sent by the code editor.
    * The JSON answer will contains discrepancies relative to the beyond language specifications to be read by the IDE.
    * JSON will follow the Language Server Protocol Specifications: https://microsoft.github.io/language-server-protocol/specification

## IDE Related requirements
1. As a user I want the software to generate and error-message if the folder-structure doesn’t match the package structure so I would get a notification if something is wrong and will cause a trouble. (P1)
1. As a user I want the software to automatically create a new file with a class definiton and an empty constructor so I could start writing code quickly.(P5)
1. As a user I want the software to support the guideline that code files are named the same as the class name because its mandatory in the beyong language. (P4)
1. As a user I want the class name be automatically the same as the file name so I can’t make a mistake against Beyond lanaguage rules. (P4)
1. As a user I want the “tab” button to increase the indentation level by 4 spaces so there would be no issues with indetations. (P2)
1. As a user I want the “tab”+”z” buttons combination to decrease the indentation level by 4 spaces so there would be no issues with indetations. (P2)
1. As user I want the software to automatically insert the right number of spaces to match the current identation level so there would be no issues with identations. (P2)
1. As a user when I insert “:::” at the begging on the line then I want the line to start with “::: “ instead of 4 spaces so unitary parts of code could stick out. (P2)
1. As a user I want to CRUD normal text files which extension is “beyond” so I could create and delete Beyond files and write code in Beyond. (P1)
1. As a user I want the files with “beyond” extension have identical content in IDE and other text editors so I could write code in other text editors also. (P1)
1. As a user I want software to provide me an auto-completion functionality so I could find the classes, methods and variables easily and conveniently. (P3) In particular the software provides auto-completion based on:   
    * reserved words of the Beyond-language 
    * built-in classes and methods of the Beyond-language 
    * classes and methods the user has already defined 
1. As a user I want the software to offer a dropdown menu when I type “.” so I could see a list of all fields and methods that are accessible in the current scope. (P2)
1. As a user I want to use a feature called codecollapse so I could easily navigate through code and make it more readable. (P2)
1. As a user I want to be able to refactor the Beyond code so I can quickly and easily change existing code. (P5) Refactoring includes:     
    * Renaming variables, fields, classes or methods
    * Inline or extract methods 
    * Encapsulate fields (that is create getters and setters) 
    * Moving methods from one class to another 
1. As a user I would like to have the software support the Beyond-package structure so I could navigate and manage the package-tree. (P1)    
    * Visualization of the package-tree has to present for quicker navigation.
    * Automatical creation and deletion of folders when packages are managed for saving time and not managing them manually.
    * Adding the first line > “package **;” , > where “**” is replaced with the package name, automatically to each file for preventing confusion between files. 
1. As a user I want to be able to jump to the implementation of class, method or field by pressing CTRL + clicking on it at the same time so I could learn more about its designated behavior quickly. (P3)
1. As a user I want to be able to see documentation for a built-in class or method by clicking on it so I could understand the code better and learn about the language faster. (P5)
1. As a user I want to manage and create bookmarks and todos so I could save and plan my work process. (P5)
1. As a user I want to configure hot-keys/key-combinations so I could write code quicker and personalize the IDE according to my needs. (P5)
1. As a user I want to be able to see list of all the classes where the method is used or implemented by right clicking on the method and selecting find all so if I need to make changes in method then I can easily find all the places where the changes have to be made. (P4)
1. As a user I want software to catch and inform me about obvious syntax errors so I my code I could quickly find mistakes. (P3) Obivious syntax errors are:      
    * missing "
    * missing ;
    * missing {
    * missing [
    * missing (
    * missing '
1. As a user I want software to check type errors so I could quickly find mistakes. List of type errors: null pointer, runtime error (P5)
1. As a user I want software to detect mismatches of constexpr-data with fridge-data the same way as type mismatches so I could quickly find mistakes and understand what type of mistake I have to made. (P3)
1. As a user I would like to have predefined strings in different colors so I could have an clear overview of code. Colours:    
    * Reserved words have to be orange (P1)
    * Identifiers have to be red (P1)
    * Numerical constants have to be green (P1)
    * String constants have to be  green (P1)
    * Field names have to be pink (P2)
    * Variables have to be yellow (P2)
    * Classes have to be purple (P2)
    * Methods have to be blue (P2)
1. As a user I want to have fields related to quantum language all be in different colors so I could have an clear overview of code. Colours:    
    * Quantum fields have to be grey
    * Fridge fields have to be beige
    * Classical fields have to be yellow





