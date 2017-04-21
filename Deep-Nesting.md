
* too many levels of nesting are make code hard to read.
* most of the time can rearrange code to reduce nesting.

Deep Nesting Example 1:
```java
public boolean do_stuff() {
    if (this_thing) {
        if (and_this) {
            if (also_this) {
                if (aswell_this) {
                    return true;
                } else {
                    return false;
                }
            } else {
                return false;
            }
        } else {
            return false;
        } 
    } else {
        return false;
    }
}
```

Deep Nesting Example 2:
```java
public boolean do_stuff() {
    if (this_thing) {
        if (and_this) {
            if (also_this) {
                if (aswell_this) {
                    return 1;
                } else {
                    return 2;
                }
            } else {
                return 3;
            }
        } else {
            return 4;
        } 
    } else {
        return 5;
    }
}
```


Deep Nesting Example 1 Solution:
```java
public boolean do_stuff() {
    if (this_thing && and_this && also_this && aswell_this) {
        return true
    }
    return false               
}
```


Deep Nesting Example 2 Solution:
```java
public boolean do_stuff() {
    if (this_thing && and_this && also_this && aswell_this) {
        return 1
    }
    if (this_thing && and_this && also_this && !aswell_this) {
        return 2
    }
    if (this_thing && and_this && !also_this) {
        return 3
    }
    if (this_thing && !and_this) {
        return 4
    }
    if (!this_thing) {
        return 5
    }
    return false               
}
```