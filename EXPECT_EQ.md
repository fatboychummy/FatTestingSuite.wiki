# Usage:
EXPECT_EQ expects two variables (hard-coded, or not).

### Example:
```
{
  section = {
    test = {EXPECT_EQ,var1,var2}
  }
}
```
where var1 and var2 are tested for "equality"

#### Example inputs:
`var1` = some function which returns the value `51`
`var2` = `51`
The above would check if 51 == 51, and if so, return it, otherwise it returns false.