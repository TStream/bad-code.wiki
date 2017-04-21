### Explain why you did it that way. Code says what and comments say why
* can write a comment before each function to explain what will happen and what will be returned (if any). 
* some IDEs can use special formatted comments for tooltips.
* Write comments as you develop/write the code because that’s when the code is fresh in your mind and you know what’s going on. You might forget why you did something if you when review your code down the road. 
* Don’t over comment, write simple and easy to read code to reduce comments. Ex:

Example 1
```java
//Get Country Code
public int firstFunction() {
    int firstNumber = 0; //used to store the country code
    /*
    * do stuff to get country code
    */
    return firstNumber;
}
```
Example 2
```java
public int GetCountryCode() {
    int countryCode = 0; 
    /*
    * do stuff to get country code
    */
    return countryCode;
}
```
 _Notice how Example 2 has descriptive names which reduce the need for comments_

* If your code isn’t really self explanatory then write short one line comments to explain