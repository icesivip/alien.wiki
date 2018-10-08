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

<li><a href ="#statements">Statements</a></li>
<ol>
<li><a href = "#">Simple Statements</a></li>
<li><a href = "#">Variable Declaration Statements</a></li>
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

### Nonempty Blocks

Nomempty blocks also follow the Kernighan and Ritchie style.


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

### Blank Lines
A blank line always has be used in the following circumstances:

<ol>
<li>Between sections of a source file to improve</li>
<li>Between class and interface definitions</li>
<li>Between methods</li>
<li>Between logical sections inside a method to improve readability</li>
<li>Before a block or a single line comment</li>
<li>Between statements</li>
</ol>

Multiple consecutive blank lines are permitted, but not required.

### Blank Spaces
A blank space always has be used in the following circumstances:

<ol>
<li>Separating any reserved word,from an open parenthesis that follows it on that line</li>
Note that a blank space should not be used between a method name and its opening parenthesis.
<li>After commas in argument lists.</li>
<li>Separating any reserved word, such as else or catch, from a closing curly brace (}) that precedes it on that line.</li>
<li>On both sides of any binary or ternary operator. <strong> Except</strong> (.)</li>
 Blank spaces should never separate unary operators such as unary minus, increment ("++"), and decrement ("--") from their operands.
<li>Writing the expressions in a for statement</li>
<li>On both sides of the double slash (//) that begins an end-of-line comment.</li>
<li>Casts should be followed by a blank space. </li>
</ol>


## Specific Constructs

### Variable Declarations

#### One variable per declaration.<br/>
Every variable declaration (field or local) declares only one variable: declarations such as int a, b; are not used. <br/>

#### Iteration Statements 
For iteration statements multiple variable declarations are acceptable in the header, and are <strong>required</strong> to be written in capital letters.<br/>

#### Where to write the declaration
Local variables are habitually declared at the start of their containing block or block-like construct.

### Arrays

#### Initializers
Any array initializer may optionally be formatted as if it were a "block-like construct." 

#### Declarations
The square brackets form a part of the type, not the variable: String[] args, not String args[].

# Naming Conventions

## Common Rules
Identifiers use only ASCII letters and digits, and, in a small number of cases noted below, underscores. 

## Rules by Identifier
<table>
   <tr>
       <td><strong>Identifier Type</strong></td>
       <td><strong>Rules for Naming</strong></td>
   </tr>
   <tr>
       <td>Packages</td>
       <td>Package names are all lowercase ASCII letters, with consecutive words simply concatenated together (no underscores).</td>
   </tr>
   <tr>
       <td>Classes</td>
       <td>Classes names should be nouns, in mixed case with the first letter of each internal word capitalized.</td>
   </tr>

   <tr>
       <td>Interfaces</td>
       <td>Interface names may be nouns or noun phrases, but may sometimes be adjectives or adjective phrases instead. They should be capitalized like class names.</td>
   </tr>

   <tr>
       <td>Methods</td>
       <td>Method names are typically verbs or verb phrases, in mixed case with the first letter lowercase, with the first letter of each internal word capitalized.</td>
   </tr>

   <tr>
       <td>Constants</td>
       <td>Constant names should be all uppercase with words separated by underscores ("_"). </td>
   </tr>

   <tr>
       <td>Variables</td>
       <td>Variables names should be all lowercase, with the exception of variables in the header of iteration methods.  They should not start with underscore _ or dollar sign $ characters, and even though both are allowed we do not encourage them.</td>
   </tr>

   <tr>
       <td> Parameters</td>
       <td> Parameter names should be all lowercase. One-character parameter names in public methods should be avoided.</td>
   </tr>
</table>

# Comments

## Block Comments
Block comments are used to provide descriptions of files, methods, data structures and algorithms. Block comments may be used at the beginning of each file and before each method. <br/>

A block comment should be preceded by a blank line to set it apart from the rest of the code.

## Single Line Comments
Short comments can appear on a single line indented to the level of the code that follows. If a comment can't be written in a single line, it should follow the block comment format (see previous definition). <br/>

A single-line comment should be preceded by a blank line. 

## Trailing Comments

Very short comments can appear on the same line as the code they describe, but should be shifted far enough to separate them from the statements. 

## End of Line Comments

The // comment delimiter can comment out a complete line or only a partial line. It shouldn't be used on consecutive multiple lines for text comments; however, it can be used in consecutive multiple lines for commenting out sections of code.

## Documentation Comments
See section: [3.ii.a Documentation Comments](https://github.com/icesivip/qsb/wiki/Code-Conventions-for-VIP-Projects:-Java.#documentation-comments)

# Statements

## Simple Statements
Each line should contain at most one statement. 

## Variable Declaration Statements
See section: [4.v. Specific Constructs](https://github.com/icesivip/qsb/wiki/Code-Conventions-for-VIP-Projects:-Java.#specific-constructs)

## return Statements
A return statement with a value should not use parentheses unless they make the return value more obvious in some way.

## Conditional Branching Statements

### if Statements
The if statements should have the following form:

![](https://github.com/icesivip/qsb/blob/master/Images/if_statements.PNG?raw=true)

### if-else Statements
The if-else statements should have the following form:

![](https://github.com/icesivip/qsb/blob/master/Images/if-else_statements.png?raw=true)

### if else-if else Statements
The if else-if else statements should have the following form:

![](https://github.com/icesivip/qsb/blob/master/Images/if-else-if-else_statements.PNG?raw=true)

## Iteration Statements

### for Statements
A for statement should have the following form:

![](https://github.com/icesivip/qsb/blob/master/Images/for_statement.png?raw=true)

An empty for statement should have the following form:

![](https://github.com/icesivip/qsb/blob/master/Images/empty-for_statement.png?raw=true)

### while Statements
A while statement should have the following form:

![](https://github.com/icesivip/qsb/blob/master/Images/while_statement.png?raw=true)

An empty while statement should have the following form:

![](https://github.com/icesivip/qsb/blob/master/Images/empty-while_statement.png?raw=true)

## switch Statements
A switch statement should have the following form:

![](https://github.com/icesivip/qsb/blob/master/Images/switch_statement.png?raw=true)

Every switch statement should include a default case. The break in the default case is redundant, but it prevents a fall-through error if later another case is added.

## try-catch Statements
A try-catch statement should have the following form:

![](https://github.com/icesivip/qsb/blob/master/Images/try-catch_statement.png?raw=true)

A try-catch statement may also be followed by finally, and it should have the following form: 

![](https://github.com/icesivip/qsb/blob/master/Images/try-catch-finally_statement.png?raw=true)

# Bibliography

