## Iteration 4
### Features:    
* Added the remaining Beyond keywords and structures to the grammar. [#6](https://github.com/karljaats/atom-ui-beyondQL/issues/6)
* Grammar now colors syntax properly. [#24](https://github.com/karljaats/atom-ui-beyondQL/issues/24)
* Decided to drop the server development and removed code that dealt with that. [#51](https://github.com/karljaats/atom-ui-beyondQL/issues/51)
* IDE has local auto-completion functionality. [#38](https://github.com/karljaats/atom-ui-beyondQL/issues/38)
* The package tree is visible in the IDE and user can delete the package and all the files it includes in the IDE. [#9](https://github.com/karljaats/atom-ui-beyondQL/issues/9)
* User can search for a keyword in a project from all files that are in the project. [#52](https://github.com/karljaats/atom-ui-beyondQL/issues/52)
### Bug fixes:  
* Application doesn't recognize some Beyond keywords. [#50](https://github.com/karljaats/atom-ui-beyondQL/issues/50)
* The server or package status bar getting stuck on "Starting 100%" is no longer relevant as the server development was dropped. [#49](https://github.com/karljaats/atom-ui-beyondQL/issues/49)
### Bugs: 
No known bugs

## Iteration 3
### Features:    
* Application now uses our language server at https://github.com/karljaats/beyond-language-server instead of the java one. [#46](https://github.com/karljaats/atom-ui-beyondQL/issues/46) 
* Tab length is now 4 spaces. [#10](https://github.com/karljaats/atom-ui-beyondQL/issues/10)  
* Indentation can now be increased by pressing tab and decreased by pressing shift+tab. [#25](https://github.com/karljaats/atom-ui-beyondQL/issues/25)  
* Application recognizes keywords that are special to Beyond [#14](https://github.com/karljaats/atom-ui-beyondQL/issues/14)  
### Bug fixes:  
None
### Bugs: 
* Application doesn't recognize some Beyond keywords. [#50](https://github.com/karljaats/atom-ui-beyondQL/issues/50)  
* The server or package status bar gets stuck on "Starting 100%" [#49](https://github.com/karljaats/atom-ui-beyondQL/issues/49)

## Iteration 2.2
Features:
* Added and created a new dependency at https://github.com/karljaats/language-beyond for syntax definition and highlighting. [#42](https://github.com/karljaats/atom-ui-beyondQL/issues/42)
* Application is now able to codecollapse code between curly brackets. [#36](https://github.com/karljaats/atom-ui-beyondQL/issues/36)
* Verified that the files are identical in Atom and other text editors. [#23](https://github.com/karljaats/atom-ui-beyondQL/issues/23)
* Application is able to CRUD .beyond files. [#22](https://github.com/karljaats/atom-ui-beyondQL/issues/22)
* Application automatically matches current indentation level. [#26](https://github.com/karljaats/atom-ui-beyondQL/issues/26)
* Some syntax highlighting/coloring is happening but that should be ignored as it is incomplete and does not match the requirements.

## Iteration 2.1
### Done this iteration:
* Fixed issues from Iteration 1
* Scope for Iteration 3
* Scope for Iteration 4
* Detailed requirements
* Add needed lines to files to be able to add Beyond language to Atom language list
* Assign IP-assignments

### Problems: 
* Application functionality
* Continous Integration
* Adding Beyond language to Atom language list

We couldn't complete these requirements due to problems with package. We couldn't make beyond-ide into Atom package because we don't have rights for repository as our client owns it. Because of that we also couldn't test application functionalities because key to that is to have Atom package. To get rights to repository we had to fill out documents and after sign them, but it took a bit more time than we excpected and due to that we still don't have the documents or rights for repository. 

Because of not having ownership of the repositories we also could not set up CI for them. So we created a substitute atom package repository at https://github.com/karljaats/atom-package-CI-test with some of our code and did the CI for that (https://travis-ci.org/karljaats/atom-package-CI-test). It builds and tests the code successfully but we were unable to get it to deploy it properly.



