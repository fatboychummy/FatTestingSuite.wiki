# Usage:
EXPECT_NOTHROW expects a function, and it's inputs.

EXPECT_NOTHROW tests a function, and if it errors, it fails.

### Example:
```
{
  section = {
    test = {EXPECT_NOTHROW,func,...}
  }
}
```

`func` is the function to be tested

`...` is(are) the function input(s)

#### Example inputs:
`func` = 
```lua
function (a,b)
  return a + b
end
```

`...` = 5, 15

The above would input `...` into `func`, like so: `func(...) --> func(5, 15)`, then run the function, and check if there was an error thrown.  In this case there would be none, and the test would pass.

***

[Go back](Tests-Index)