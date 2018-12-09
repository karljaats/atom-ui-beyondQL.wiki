## Functional Testing

| Fuctional Requirements  | Steps | Result |
| ------------- | ------------- | ------------- |
|  CRUD text files which extension is “beyond” | 1. Open the IDE 2. Click file->new file 3. Click file->save 4. Add some beyond code 5. Click file->save 6. On the project view right click on the file name and select delete | OK |
| Files with “beyond” extension have identical content in IDE and other text editors | 1. Create file with ".beyond" extension" in atom 2. Open the file in NotePad 3. Open the file in NotePad++ 4. Open the file in VisualStudio 5. Open the file with Microsoft word 6. Open the file in WordPad | OK |
| Predefined strings are in different colors. | 1. Open the IDE 2. Open or write code which contains keywords special to Beyond, keywords that exist in Java and Beyond. | OK |
|  “tab” button to increases the indentation level by 4 spaces. | 1. Open the IDE 2. Open Beyond file in the IDE 3. Press "tab" button. 4. Select a lot of text 5. Press tab button | OK |
| “tab”+”shift” buttons combination decrease the indentation level by 4 spaces. | 1. Open the IDE 2. Open Beyond file in the IDE 3. Press "tab"+"shift" buttons. 4. Select a lot of text 5. Press "tab"+"shift" buttons | OK |
| Software automatically inserts the right number of spaces to match the current identation level. | 1. Open the IDE 2. Open Beyond file in the IDE 3. Press "enter" after random lines 4. write an if statement 5. write a cycle 6. start new method 7. Write '{' to code 8. Write '}' to code | OK |
| Application has codecollapse feature |  1. Open the IDE 2. Open Beyond file in the IDE 3. Codecollapse a class 4. Replaps the class again 4. Codecollapse a method and relaps it 5. Codecollapse an if statement and relaps it 6. Codecollapse a cycle and relapse it | OK |
| The software supports the Beyond-package structure |  1. Open the IDE 2. Open Beyond file in the IDE 3. Look at the left sidebar 4. Delete the package | OK |
| Software provides an local auto-completion functionality | 1. Open the IDE 2. Open Beyond file in the IDE with some code 3. Start typing some word what already exists in the file | OK |
| User is able to refactor the Beyond code so I can quickly and easily change existing code | 1. Open the IDE 2. Open some package with beyond files in the IDE 3. Click Find -> Find in project 4. Type what you want to change to the "Find in project" field and click "Find all" 5. Type what you want to replace to the "Replace in project" field and click "Replace all or click Find->Replace next or click Find->Find next | OK |

## Non-Functional Testing
| Non-functional Requirement  | Result |
| ------------- | ------------- |
| Scrolling up or down in a 500 line file should not take more than 1 second. | OK |
| The Atom plugin for the quantum programming language Beyond will have AGPL licence and it will be based on Atom Java package   | OK |
| The software installation after Atom is installed will simply mean finding the package in the package manager and clicking install. | OK |
| Searching from file that has 100 000 lines won't make the IDE crash or noticeably slower compared to searching from file that has 500 lines, this means that it won't take more than 1 second. | OK |


### Usability testing
1. Go to https://github.com/karljaats/atom-ui-beyondQL
1. Look at ReadMe and try to install the application
1. After installation open atom and try to open a Beyond file in the IDE
1. Delete the file in the IDE
1. Make a new Beyond file
1. Code in Beyond
1. Rename the file

| Person nr.  | Notes |
| ------------- | ------------- |
| 1 | In the ReadMe file should be a link from where I could install Atom itself. |
| 2 | There should be a bit more details how to install the Atom package. Didn't know that have to save file with .beyond extension, maybe state it somewhere in the ReadME. |
| 3 | Everything was understandable. |
| 4 | There should be a bit more details how to install the Atom package. |
| 5 | Creating beyond file was confusing, because I didn't know that in order to get the grammar syntax I have to save it with .beyond extension |


