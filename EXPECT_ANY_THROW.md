# Usage:
EXPECT_ANY_THROW expects a function, and it's inputs

EXPECT_ANY_THROW runs the function, and checks if it errors.  If it does, it passes; if it doesn't, it fails.

### Example:
```
{
  section = {
    test = {EXPECT_ANY_THROW,func,...}
  }
}
```
`func` is any function

`...` is the inputs to the function

#### Example inputs:
`func` = 
```lua
function (a, b)
  if a % 54 + 5 / 2 * b == 2 then
    error("I don't even know wtf this is!"
  else
    return a / 3 + b
end
```

`...` = 5, 15

EXPECT_ANY_THROW will run the function with it's inputs, then check if the function throws ANY error at all.

***

[Go back](Tests-Index)