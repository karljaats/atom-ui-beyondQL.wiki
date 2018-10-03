Link to [[Functional Requirements|Functional Requirements]]
## UC-1 
**Description**  
The software should generate and error-message if the folder-structure doesn’t match the package structure.  
**Preconditions**  
* User has a .beyond file open.
* The package declaration at the top of the file does not correspond to the folder structure where the file is located  

**Primary actor**  
User  

**Main scenario**  
1. The package declaration is underlined in red and an exclamation mark is shown next to the line number
2. User hovers over the underlined text or the exclamation mark and is shown an error-message detailing the problem
3. User changes either the package declaration or the folder structure so they match  

**Alternative scenario**  
* User does nothing and the problem remains  

## UC-2 
**Description**  
The “tab” button should increase the indentation level by 4 spaces.

**Preconditions**  
* User has a .beyond file open.

**Primary actor**  
User

**Main scenario**  
1. User presses the "tab" button
2. The indentation is increased by 4 spaces  