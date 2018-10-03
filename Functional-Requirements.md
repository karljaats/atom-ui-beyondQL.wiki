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
1. As a user I want the software to generate an error-message if the folder-structure doesn’t match the package structure. (P1)
1. As a user I want to CRUD normal text files which extension is “beyond”. (P1)
1. As a user I want the files with “beyond” extension have identical content in IDE and other text editors. (P1)
1. As a user I would like to have the software support the Beyond-package structure. (P1)    
1. As a user I would like to have predefined strings in different colors. (P1)  
1. As a user I want the “tab” button to increase the indentation level by 4 spaces. (P2)
1. As a user I want the “tab”+”z” buttons combination to decrease the indentation level by 4 spaces. (P2)
1. As a user when I insert “:::” at the begging on the line then I want the line to start with “::: “ instead of 4 spaces. (P2)
1. As user I want the software to automatically insert the right number of spaces to match the current identation level. (P2)
1. As a user I want the software to offer a dropdown menu when I type “.”. (P2)
1. As a user I want to the application to have codecollapse feature. (P2)
1. As a user I want to be able to jump to the implementation of class, method or field by pressing CTRL + clicking on it at the same time. (P3)
1. As a user I want software to provide me an auto-completion functionality. (P3)
1. As a user I want software to detect mismatches of constexpr-data with fridge-data the same way as type mismatches. (P3)
1. As a user I want the software to support the guideline that code files are named the same as the class name. (P4)
1. As a user I want the class name be automatically the same as the file name. (P4)
1. As a user I want to be able to see list of all the classes where the method is used or implemented by right clicking on the method and selecting find all. (P4)
1. As a user I want the software to automatically create a new file with a class definiton and an empty constructor.(P5)
1. As a user I want to be able to refactor the Beyond code so I can quickly and easily change existing code. (P5) 
1. As a user I want to be able to see documentation for a built-in class or method by clicking on it. (P5)
1. As a user I want to manage and create bookmarks and to-dos. (P5)
1. As a user I want to configure hot-keys/key-combinations. (P5)
1. As a user I want software to catch and inform me about obvious syntax errors. (P3)
1. As a user I want software to check type errors. List of type errors: null pointer, runtime error (P5)
1. As a user I want to have fields related to quantum language all be in different colors. (P5)





