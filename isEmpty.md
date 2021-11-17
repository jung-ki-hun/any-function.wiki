This function is a function that verifies the validity of a variable or object.

```
var isEmpty = (...str) => { 
    for (let i_str of str) {
        if (typeof i_str == "undefined" || i_str == null || i_str == ""||(i_str !== null && typeof i_str === "object" && !Object.keys(i_str).length) )
            return true;
        else
            return false;
    }
}
```