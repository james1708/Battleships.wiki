# Converting from VB to C#
There are multiple tools, both free and paid, available online to assist in converting VB code fragments and files to C# but each vary in quality and usefulness. The following tools have been considered for use in converting our Battleship codebase. 

## Carlo's Ag Code Translator 
_url: http://www.carlosag.net/Tools/CodeTranslator/_

Carlo's Ag Code Translator is a free online tool that accepts both file input and basic text input and returns a converted output in either C# or VB code. 
### pros:
* free
* accepts complete file input
* converts C#, VB.net, typescript, Java
### cons:
* struggles with operator overloading converting
* cannot convert entire projects
* doesn't ensure all code paths return values for properties/methods

## DeveloperFusion
_url:https://www.developerfusion.com/tools/convert/csharp-to-vb/_

Like Carlo'sAG DeveloperFusion offers a free online tool that allows you to enter code snippets and convert them between code standards.
### pros:
* free
* converts between C#, VB.net, Python, Ruby
* doesn't ensure all code paths return values for properties/methods
### cons:
* cannot convert entire files, only accepts text entry
* struggles with operator overloading converting
* cannot convert entire projects
* doesn't ensure all code paths return values for properties/methods

## Tangible Software Solutions
_url:https://www.tangiblesoftwaresolutions.com/_

Tangible Software Solutions offer a program that converts between C# and VB.net with a paid version and a 15 day trial version. 
### pros:
* converts between C# and VBnet
* can convert entire projects and code bases
* can accomodate operator overloading
* ensures all code path's return values
### cons:
* paid or limited trial
* does not convert a wide range of code standards.

## Decision
Due to the limited student budget it isn't feasible to purchase software specifically for our project application, instead it is more ideal, although there are issues involved in accuracy and how much of the code base it can convert at once, to use one of the free online tools found to convert the code base in smaller increments. Carlo's Ag has been seen to be the more reliable code converter and being able to upload entire files is much more efficient but when there are issues it can be helpful to try DeveloperFusion's converter as well. 

It has also been seen that the online tools can struggle to convert code with excessive commenting and if there are problems converting larger chunks of code it can be broken down into smaller fragments and converting them individually, reimplementing comments as necessary to the converted code.  




