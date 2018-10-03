 # Content
<ol>
<li><a href ="#introduction">Introduction</a></li>
<ol>
<li><a href ="#importance-of-having-code-conventions">Importance of having Code Conventions</a></li>
</ol>

<li><a href ="#file-basics">File Basics</a></li>
<ol>
<li><a href ="#file-names-and-suffixes">File Names and Suffixes</a></li>
</ol>

<li><a href ="#file-structure">File Structure</a></li>
<ol>
<li><a href ="#license-or-copyright-information-if-present">License or Copyright Information (if present)</a></li>
<li><a href ="#java-source-files">Java Source Files</a></li>
<ol>
<li><a href ="#documentation-comments">Documentation Comments</a></li>
<li><a href ="#package-and-import-statements">Package and Import Statements</a></li>
<li><a href ="#class-and-interface-statements">Class and Interface Statements</a></li>
</ol>
</ol>

<li><a href ="#formatting">Formatting</a></li>
<ol>
<li><a href ="#braces">Braces</a></li>
<li><a href ="#block-identation">Block Identation</a></li>
<li><a href ="#lines">Lines</a></li>
<li><a href ="#whitespace">Whitespace</a></li>
<li><a href ="#specific-constructs">Specific Constructs</a></li>
</ol>

<li><a href ="#naming-conventions">Naming Conventions</a></li>
<ol>
<li><a href ="#common-rules">Common Rules</a></li>
<li><a href ="#rules-by-identifier">Rules by Identifier</a></li>
</ol>

<li><a href ="#comments">Comments</a></li>
<ol>
<li><a href = "#block-comments">Block Comments</a></li>
<li><a href = "#single-line-comments">Single Line Comments</a></li>
<li><a href = "#trailing-comments">Trailing Comments</a></li>
<li><a href = "#end-of-line-comments">End of Line Comments</a></li>
<li><a href = "#documentation-comments">Documentation Comments</a></li>
</ol>

<li><a href ="#declarations">Declarations</a></li>
<ol>
<li><a href = "#number-per-line">Number per Line</a></li>
<li><a href = "#initialization">Initialization</a></li>
<li><a href = "#placement">Placement</a></li>
<li><a href = "#placement">Class and Interface</a></li>
</ol>

<li><a href ="#statements">Statements</a></li>
<ol>
<li><a href = "#">Simple Statements</a></li>
<li><a href = "#">Variable Declaration Statements</a></li>
<li><a href = "#">Assignment statements</a></li>

<li><a href = "#">return Statements</a></li>
<li><a href = "#">Conditional Branching Statements</a></li>

<ol>
<li><a href = "#">if Statements</a></li>
<li><a href = "#">if-else Statements</a></li>
<li><a href = "#">if else-if else Statements</a></li>
</ol>

<li><a href = "#">Iteration Statements</a></li>
<ol>
<li><a href = "#">for Statements</a></li>
<li><a href = "#">while Statements</a></li>
</ol>

<li><a href = "#">switch Statements</a></li>
<li><a href = "#">try-catch Statements</a></li>
</ol>

<li><a href = "#">Programming Practices</a></li>
<ol>
<li><a href = "#">Access to Instance and Class Variables</a></li>
<li><a href = "#">@Override tag</a></li>
<li><a href = "#">Caught Exceptions</a></li>
<li><a href = "#">Expressions before `?' in the Conditional Operator</a></li>
</ol>

<li><a href = "#bibliography">Bibliography</a></li>
</ol>

# Introduction
This document has the purpose to define VIP's (ICESI) coding standards for source code in the Java™ Programming Language for all of it's projects.


## Importance of Having Code Conventions

Code Conventions are key in the software structural quality. <br/>
Programmers are recommended to use this guidelines because:

* They improve readability, allowing programmers and engineers to understand new code easily.
* Most of the lifetime cost of a software goes to maintenance so it's important to have guidelines to help understand it and make the process easier.
* There is almost a zero chance that the original author is going to maintain the software for its whole life.z


# File Basics
## Source File Names and Suffixes

For Suffixes, Java uses: 

<table>
   <tr>
       <td><strong>File Type</strong></td>
       <td><strong>Suffix</strong></td>
   </tr>
   <tr>
       <td>Java source</td>
       <td>.java</td>
   </tr>
   <tr>
       <td>Java bytecode</td>
       <td>.class</td>
   </tr>
</table>

The <strong>source file's name</strong> consists of the case-sensitive name.<br/>

# File Structure

## License or Copyright Information
If there exist license or copyright information, it belongs in this file.

## Java Source Files
A source file consists of:<br/>
<ol>
<li>License or copyright information, if present</li>
<li>Package statement</li>
<li>Import statements</li>
<li>Exactly one top-level class</li>
<li>Exactly one blank line separates each section that is present.</li>
</ol>

### Documentation Comments
Every source files begin with a c-style comment that has the class name, version information, date, and copyright information:

![](https://github.com/icesivip/qsb/blob/master/Images/documentation-comment.png?raw=true)

### Package and Import Statements

After the documentation comments, the first line of a Java source file is a package statement followed by import statements.

![](https://github.com/icesivip/qsb/blob/master/Images/package-import.png?raw=true)

### Class and Interface Statements

Parts of a class or interface declaration, in the correct order: 

<ol>
<li>Class/interface documentation comment ( /**...*/)</li>
<li>Class/interface statement</li>
<li>Class/interface implementation comment ( /*...*/), if necessary</li>
<li>Class (static) variables</li>
<ol>
<li>Public class variables</li>
<li>Protected class variables</li>
<li>No access modifier varibles</li>
<li>Private variables</li>
</ol>
</ol>


# Formatting
## Braces
### Where to Use Braces
Braces are used with conditional (if, if-else, if else-if else), iteration (for, do and while) and try/catch/finally statements, even when the body is empty or contains a single statement.

### Empty Blocks
An empty block should follow the Kernighan and Ritchie style:

<ul>
<li>No line break before the opening brace.</li>
<li>Line break after the opening brace.</li>
<li>Line break before the closing brace.</li>
<li>Line break after the closing brace, only if that brace terminates a statement or terminates the body of a method, constructor, or named class. There is no line break after the brace if it is followed by else or a comma.</li>
</ul>

For empty blocks braces may be closed immediately after they are opened, with no characters or line break in between, only if they aren't part of a multi-block statement.

-3-

### Nonempty Blocks

Nomempty blocks also follow the Kernighan and Ritchie style.

-4-

## Block Identation
The ident increases by two for every new block or block-like construct. Once the block ends the indent goes back to the previous indent level.

## Lines
### One Statement per Line
Each statement is followed by a line break.

### Line Length
Each line should have a shorter length than 80 characters.

### Line Wrapping

General rules to break an expression that doesn't fit on a single line: 
<ul>
<li>Prefer higher syntactic level breaks.</li>
<li>Break after a comma.</li>
<li>Break before an operator.</li>
<li>Align the new line with the beginning of the expression at the same level on the previous line.</li>
</ul>

## Whitespace

A blank line always has be used in the following circumstances:

<ol>
<li>Between sections of a source file to improve</li>
<li>Between class and interface definitions</li>
<li>Between methods</li>
<li>Between logical sections inside a method to improve readability</li>
</ol>