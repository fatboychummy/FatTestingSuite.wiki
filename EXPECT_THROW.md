# Usage:
EXPECT_THROW expects a function, an error, and the function inputs

EXPECT_THROW runs the function, then checks if the error it produces matches the error inputted.

### Example:
```
{
  section = {
    test = {EXPECT_THROW,func,expected_error,...}
  }
}
```
`func` is a function to be tested (it's important that this function is passed by reference, not called and the result returned)

`expected_error` is what the expected error should be.

`...` the inputs to `func`

**Note:** This function strips "filename.lua:15: " from the error, so the expected error does not need the extra bloat.

#### Example inputs:
`func` = 
```lua
function(a,b)
  if a == 5 then
    error("a cannot be five!")
  else
    return a + b
  end
end
```

`expected_error` = "a cannot be five!"

`...` = 5, 15

The above would run the function inputted to `func`, like so:

`func(...)`, which would resolve to `func(5, 15)`

Then, it will listen for errors, and compare the error to `expected_error`.

***

[Go back](Tests-Index)