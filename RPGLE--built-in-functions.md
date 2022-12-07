1.%SUBST(string :Starting position : length)

This will be used to extract part of string.
Note : Length parameter is not mandatory if whole string needs to be extracted from start position till end.



2.%SCAN : This is used to search character inside a string.
%scan(char to be scanned : string where char needs to be scanned :start position )

3 %CHAR  : To change numeric/date value to a character.
%char(value which needs to be converted)
This also has second parameter, If we are converting date to a character value second parameter can be used to define date format which input variable is having.

4.%XLATE : This is used for translation purpose.
%xlate(from:To:String)

This will translate all character from one value to another value in string.
It can also be used to translate set of characters within a constant.


5.%len () : This built in function is used to get length of string

6.	%trim()  , %triml() , %trimr(): This built in functions are  used to trim spaces/characters in particular string from both ends/ left/right.

7.	%CHECK 
%CHECK function is used to find the position for non-occurrence of a character in a string.
The format of this function is %CHECK(comparator : base string {: Start position}).

8.%CHECKR function is used to find the position for non-occurrence of a character in a string from Right.
The format of this function is %CHECK(comparator: base string {: Start position})

9 %DEC : %DEC converts the value of the first parameter to decimal (packed) format.


