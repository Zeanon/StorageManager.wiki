# ThunderFile

## Introduction
 ThunderFile is a File-Type developed by Zeanon, it aims to delivergood performance, while being very readable for humans and easy to utilize.
 <br>To get Syntax Highlighting for it in Notepad++ just import the custom language located in the libs folder in the Project.
 <br>

 ## Syntax
 Comments: You simply write a comment by using #, a comment has to be in it's own line, whereas the indentation does not matter.
 ```Java
 #This is a comment
 # This as well
 ```

 key-value-pair: key = value
 sub blocks: 
 ```Java
 block {
     key = value
 }
 ```
 Lists:
 ```Java
 list = [value1, value2, value3]
 ```
 or
 ```Java
 list = [
     - key1
     - key2
 ]
 ```
 Pairs:
 ```Java
 pair = ["key" "value"]
 ```
 Note the missing comma and the quotation marks.
 <br>
 Indentation does not matter, just the opener and closer chars matter.
 <br>
 <br>Example:
 ```Java
 # This is an example file
 here is {
     a nested {
         key = value
         list = [value1, value2]
         another list = [
             - another value1
             - another value2
         ]
     }
 }