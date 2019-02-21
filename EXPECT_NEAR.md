# Usage:
EXPECT_NEAR expects three variables (hard-coded, or not).

### Example:
```
{
  section = {
    test = {EXPECT_NEAR,var1,var2,max_difference}
  }
}
```
where `var1` and `var2` can only be `max_difference` apart.

#### Example inputs:
`var1` = 13.5
`var2` = 14
`max_difference` = 1
The above would check if 13.5 and 14 are within 1 of each-other.