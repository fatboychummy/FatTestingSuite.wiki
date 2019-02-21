# Example output
**Note: The file which creates this output is included in the repo**

```
[RUN   ]: testEQ.Pass(3, 3)
[    OK]: testEQ.Pass(3, 3)
[RUN   ]: testEQ.Fail(3, 5)
  EXPECT_EQ: 3 does not equal 5.
[ ERROR]: testEQ.Fail(3, 5)
All tests for section testEQ completed.
1 failed test(s).
---------------------------------
[RUN   ]: expTHROW.throwFailOk(function, "anError", 3)
  EXPECT_THROW: function did not throw error.
[ ERROR]: expTHROW.throwFailOk(function, "anError", 3)
[RUN   ]: expTHROW.throwPass(function, "a", "a")
[    OK]: expTHROW.throwPass(function, "a", "a")
[RUN   ]: expTHROW.throwFailWrongErr(function, "b", "a")
  EXPECT_THROW: 
    a (thrown)
    b (expected)
  errors do not match.
[ ERROR]: expTHROW.throwFailWrongErr(function, "b", "a")
All tests for section expTHROW completed.
2 failed test(s).
---------------------------------
[RUN   ]: expANYTHROW.failNoError(function, "h")
  EXPECT_ANY_THROW: function did not throw error.
[ ERROR]: expANYTHROW.failNoError(function, "h")
[RUN   ]: expANYTHROW.passSomeError(function, "blablabla")
[    OK]: expANYTHROW.passSomeError(function, "blablabla")
All tests for section expANYTHROW completed.
1 failed test(s).
---------------------------------
[RUN   ]: expCUSTOM.errTest(function, "Custom error!")
  EXPECT_CUSTOM: Test function threw an error 
    testAllTests.lua:38: Custom error!
[ ERROR]: expCUSTOM.errTest(function, "Custom error!")
[RUN   ]: expCUSTOM.failTest(function, false, "This is a custom error message!")
  EXPECT_CUSTOM: This is a custom error message!
[ ERROR]: expCUSTOM.failTest(function, false, "This is a custom error message!")
[RUN   ]: expCUSTOM.passTest(function, true)
[    OK]: expCUSTOM.passTest(function, true)
All tests for section expCUSTOM completed.
2 failed test(s).
---------------------------------
[RUN   ]: expNOTHROW.noThrowPass(function, "a")
[    OK]: expNOTHROW.noThrowPass(function, "a")
[RUN   ]: expNOTHROW.noThrowFail(function, "a")
  EXPECT_NOTHROW: function threw error:
  testAllTests.lua:31: a
[ ERROR]: expNOTHROW.noThrowFail(function, "a")
All tests for section expNOTHROW completed.
1 failed test(s).
---------------------------------
[RUN   ]: testNEAR.Pass(15.87, 15.89, 0.020001)
[    OK]: testNEAR.Pass(15.87, 15.89, 0.020001)
[RUN   ]: testNEAR.Fail(100.3, 93.5, 5)
  EXPECT_NEAR: 100.3, and 93.5 are 6.8 apart, which is greater than 5.
[ ERROR]: testNEAR.Fail(100.3, 93.5, 5)
All tests for section testNEAR completed.
1 failed test(s).
---------------------------------
[RUN   ]: auto.autoFail()
  Forceful failure
[ ERROR]: auto.autoFail()
[RUN   ]: auto.autoPass()
[    OK]: auto.autoPass()
[RUN   ]: auto.autoErr()
Unexpected error in section auto, function autoErr.
  .///testFuncs.lua:66: Forced Error
[ FAULT]: auto.autoErr()
All tests for section auto completed.
2 failed test(s).
---------------------------------
All tests complete.
There were 10 failed test(s).
Failures:
  testEQ (1 failure)
  expTHROW (2 failures)
  expANYTHROW (1 failure)
  expCUSTOM (2 failures)
  expNOTHROW (1 failure)
  testNEAR (1 failure)
  auto (2 failures)
```

***

[Go back](Tests-Index)