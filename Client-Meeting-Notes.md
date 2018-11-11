## First Meeting (11.09.2018)
Questions:
* Is it correct that it should be a plugin/package for Atom? If not then what should it be?
* Why the system will be built?
* What problem it will solve or what opportunity is it meant to exploit? Why is it needed?
* Who would be the typical users of the system? Why will each user type use the system?, What problem it solves? How will the software help the user?
* When (in which circumstances) will each user use the system?
* Should it be in specific language? Node.js?
* What specific quantum programming language will it be for?
* What exactly are the expected features?
* Will it be just a source code editor or will it need other stuff like some build-automation tools or a debugger or even some sort of integrated compiler/interpreter?
* How good auto-complete function should it have? A simple auto-complete that only knows words that have been written in the same file before is built in to Atom.
* What is meant by code navigation?
* What is meant by document formatting?
* What is meant by diagnostics?
* Does "visual separation of classical and quantum code" mean just different colors?
* Is there any other required features related specifically to quantum code?
* Is there any other required features? like syntax highlighting, intention?
* How we will continue communicating?
* Is there anything else you would like to add?

Participants: Dirk, Klaarika, Marilin, Karl
Recording: https://drive.google.com/file/d/1CSBrJ2YlGLUjREmNylyDzM8_fYg2SiQS/view

Yes, it should be a package for atom.
It’s a new programming language for quantum computer and this is why the IDE is needed. It’s very similar to Java, but there are some differences. People need IDE to use this language. Can’t learn it without them, because this is a new language that they invented. They want to send us some code examples and document describing the syntax. In what kind of format should that be? Syntax is probably read by some other computer program? We will have to give them a deadline!!!

Typical users will mostly be geeks at universitys who study/research quantum computing.

The programming language for the package will be decided by us.

Features that are needed: usual things that people expect from the IDE. We should ask this one again from Vincent! Really important: same piece of code can behave slightly different depending on there it is located (what the contaxt is). 

Unitary and non-unitary - different colouring to these code snippets.  Syntax highligting - highlight the keywords etc. 

Code navigation - some kind of method that if there is a method that is called in another class (in the same project) then you can jump there. How do they want it to happen? Document formating - idententation, new lines etc Diagnositics - don’t know Should ask again about it Any other related to quantum - some built-in classes.

It’s going to have some licence, but at first it should not be public and they are going to share github repository with us Should ask when; Before we start to coding we have to sign some copyright papers! GPL licence and then we own copyright 

**What we have to do now**
* Get to know how atom works.
* Research about atom Java plugins: how are they made, in which language are they made, what licence they have, can we reuse some other plugin’s code (will it help us and is it legal)
* Ask for documentation of this language
* Ask again about licence and copyright etc and we should tell them when we will start coding (Freesoftware foundation)
* Vincent is responsible for the project, if he doesnt give us code examples then we should ask for them
* GPL licence
* Give actual coding start date to the client
* Ask and think about functional and non-functional requirements

## Second meeting (13.09.2018)

Participants: Vincent, Marilin, Karl, Maxandre

Implementing a compiler for a quantum language. To be able later to use this  compiler and language with an IDE.
It’s a language for quantum computer.


The more features the better, std things you want to do.
Highlighting
Autocompletion
Integrated documentation
Click-jump
Auto-indent

Good code quality is important cause the project will continue later.

No specifications written already.

No concrete picture of what they need, the std kind of things you need.

Language specification will be provided in human-readable and machine-readable format.

A button to compile the code will be needed. But the compiler will certainly not be ready in time.

Atom is preferred but not mandatory.


two different types of methods, unitary and not. Each one has different features for exemple.

There is some specifications like three columns.
Agile cause things may change in the future.

The package system is the same as java.
No code is supported yet, so we should not emphasize on this. But return types will be different. (Fridges variables, data, import)
Probably three types of quantum variables.


Meeting every time at 6 on thursday.

They will write specifications, a sent them to us on monday 17th of september in the afternoon.


## Third meeting (20.09.2018)

Participants: Klaarika, Marilin, Karl, Maxandre, Vincent    
Topics: get more details about requirements, discuss language server

BIF.02.03 doesn't matter which way it is automated   
":::" is in front of unitary statements, so it will stick out   
For identing blocks tab is okay   
The file will be saved exactly as the users saves it, no changes   
Reserved words -> private, public, boolean etc (keywords)   
BIF.02.07 "current scope" means that it will only show the fields and methods that user can use in that place and not the ones that are out of reach (in some private class to which we dont have access to or sth like that)    
The coloring and highligting colours will be chosen by us (Should be different for 'fridge' etc)   
Package node - should show as a tree different nodes etc or as file tree   
BIF.05.03 User is somehow (we should decide how) able to read more about documentation    
BIF.05.06 Give a list of all occurances in subclasses etc (So user could be able to know where he has to delete/change sth)   
Syntax errors - we should google a bit about it, f.e missing ";" or missing "(" etc   
Most common operating systems (Search what versions does atom support)

## Fourth meeting (04.10.2018)

Participants: Karl, Vincent 

The client promised to have a look at the use cases, functional and non functional requirements and let us know if there is something wrong with them.  
The current plan(might be changed) for the beyond language is that it will not have a locally installed component unlike java which has the jre and jdk.

## Fifth meeting (11.10.2018)

Participants: Karl, Vincent 

Talked about the consideration and assignment documents and about signing them.
Fixed a little problem with use case 4.
Vincent will ask Dirk about making the repo public.

## Meeting on 18.10.2018

Participants: Karl, Marilin, Klaarika, Vincent, Dirk

Ownership of the repositories was transfered to Karl.

## Meeting on 25.10.2018

Participants: Karl, Marilin, Vincent

Showed the client our progress and the current state of the application.

## Meeting on 08.11.2018

Partisipants: Karl, Vincent

Resolved some questions we had about the syntax of the Beyond language.