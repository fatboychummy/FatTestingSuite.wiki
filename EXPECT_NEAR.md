# Usage:
EXPECT_NEAR expects three variables (hard-coded, or not).

EXPECT_NEAR tests two variables and checks if they are within a small difference of each-other.

### Example:
```
{
  section = {
    test = {EXPECT_NEAR,var1,var2,max_difference}
  }
}
```
`var1` = some value

`var2` = some other value

`max_difference` = a value which represents the `max_difference` between `var1` and `var2`

#### Example inputs:
`var1` = 13.5

`var2` = 14

`max_difference` = 1

The above would check if 13.5 and 14 are within 1 of each-other.

***

[Go back](Tests-Index)