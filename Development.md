Building product
-------------------
The product will be built in JAVA.
Product development environment is Eclipse for Android (SDK)
http://developer.android.com/sdk/installing/installing-adt.html

Product distribution
--------------
The product will be distributed through google app engine

Code sharing
--------------
The code-sharing will be using git / github


Coding Conventions
-----------------------------

### * Variable and function names *
   You can select one of the two following styles names of variables, and functions:
######1. lowercase and uppercase letter at the beginning of each word that is not first.<br />
          int funcName (int num)<br />
          {<br />
               numVar = 0;<br />
               return numVar + num;<br />
          }<br />
           <br />
######2. The only lowercase letters, and the underscore character to separate words.<br />
         int func_name (int num)<br />
         {<br />
              num_var = 0;<br />
              return num_var + num;<br />
         }<br />


### * Macros, consts, enum *
   Large and underscore between words:  MAX_SIZE 55

### * Indexes *
   Will be k, j, i