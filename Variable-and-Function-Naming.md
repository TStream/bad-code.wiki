
* Make sure variable and function/method names are descriptive and meaningful. As mentioned on the comments page ([[Comments]]), well named variables and functions reduce the need for comments

* one exception is Temporary variables. These can be seen more commonly in for and foreach loops. Even though these temp variables are usually named using are a single letter or two they should stay consistent. i.e if you use i in one forloop you should use it in all your for loops (unless you have a for loop nested in a for loop. In this case use another letter like j and use that for all other for loops nested in for loops). 
    * common letters used for some of these temp variables are:
        * i,j = loop index, 
		k = keys, v = values

Example of for loop variables
```java
for (var i = 0; i <= array.length ; i++) {
   for (var j = 0; j <=0 second_array.length; j++){
       compare(array[i],second_array[j])
   }
}
```

Example of map variables
```java
Map fruits = new HashMap();
// Add some fruits.
fruits.put("apple", 5);
fruits.put("banana", 3);
fruits.put("kiwi", 4);
fruits.put("orange", 10);

// Iterate over all fruits.
for(String k: fruits.keySet()){
   v = fruits.get(k)
   System.out.println(k + " - " + v)
}
```