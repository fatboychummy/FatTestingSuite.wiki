# Usage:
EXPECT_EQ expects two variables (hard-coded, or not).

EXPECT_EQ checks if the two inputs are "equal" and passed if they are, fails if not.

### Example:
```
{
  section = {
    test = {EXPECT_EQ,var1,var2}
  }
}
```
`var1` is any value

`var2` is any value

#### Example inputs:
`var1` = some function which returns the value `51`

`var2` = `51`

The above would check if 51 == 51, and if so, return it, otherwise it returns false.

***

[Go back](Tests-Index)