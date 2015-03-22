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
   You can select one of the two following styles names of variables, and functions:*same paragraph*
   1. lowercase and uppercase letter at the beginning of each word that is not first.*same paragraph*
          int funcName (int num) *same paragraph*
          {*same paragraph*
               numVar = 0;*same paragraph*
               return numVar + num;*same paragraph*
          }*separate paragraph*
    2. The only lowercase letters, and the underscore character to separate words.*same paragraph*
         int func_name (int num) *same paragraph*
         {*same paragraph*
              num_var = 0;*same paragraph*
              return num_var + num;*same paragraph*
         }*same paragraph*


### * Macros, consts, enum *
   Large and underscore between words:  MAX_SIZE 55

### * Indexes *
   Will be k, j, i