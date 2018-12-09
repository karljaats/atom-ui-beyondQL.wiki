1. The Software is built on top of Atom v1.30.0 and atom-ide-ui v0.13.0.
1. The Software works in the following systems: Windows 10 version 1803, Ubuntu 18.04.1 LTS and macOS 10.13.
1. Code has to follow the Crockford’s code convention: http://crockford.com/javascript/code.html 
1. Project has to follow the ETSF Guidelines for code development and code documentation: https://www.etsf.eu/system/files/users/SottileF/XG_NQETSFRules.pdf 
1. The software installation after Atom is installed will simply mean finding the package in the package manager and clicking install.
1. Code should have 0 javascript errors according to javascript validator: https://codebeautify.org/jsvalidate
1. The Atom plugin for the quantum programming language Beyond will have AGPL licence and it will be based on Atom Java package https://github.com/atom/ide-java.
1. Communication between atom and the language processing server will be done with the “Language Server Protocol” (LSP) using json-rpc trough a Socket, Specifications for LSP : https://microsoft.github.io/language-server-protocol/specification Specifications for JSON-RPC: https://www.jsonrpc.org/specification
1. The Beyond Language Server will be hosted on a separate repository under the Eclipse Public License 2.0 and written in java and it will be based on The Eclipse JDT Language Server https://github.com/eclipse/eclipse.jdt.ls. 
1. Language analysis and processing will be done through a Language processing server hosted on the user’s computer, in a separate process.   
1. The project will follow java coding standards according to the Google Java Style Guide: https://google.github.io/styleguide/javaguide.html
1. Scrolling up or down in a 500 line file should not take more than 1 second.
1. Searching from file that has 100 000 lines won't make the IDE crash or noticeably slower compared to searching from file that has 500 lines, this means that it won't take more than 1 second.

