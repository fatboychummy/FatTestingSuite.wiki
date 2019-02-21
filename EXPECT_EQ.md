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