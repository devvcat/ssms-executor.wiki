[The 'ExecutorPackage' package did not load correctly](#the-executorpackage-package-did-not-load-correctly)

[~~Hardcoded key binding~~](#hardcoded-key-binding)


***


### The 'ExecutorPackage' package did not load correctly
After installation of the `SSMS Executor` extension on SSMS 2014/6/7, the following warning is displayed:

![](https://camo.githubusercontent.com/543f1216e56013e5f15b9f80d68206d0e2673647/687474703a2f2f646576766361742e636f6d2f73736d732d6578656375746f722f6973737565732f33302d30392d323031362d31322d30302d34362e706e67)

* Click 'No' and restart SSMS

### Hardcoded key binding
* Change the key binding in `ExecutorPackage.vsct' and re-compile the project
* Key mapping can now be changed from `Tools/Options/Keyboard`

Search for commands:

```
Tools.ExecuteStatement
Tools.ExecuteInnerStatement
```

Make sure to assign the new shortcuts in `SQL Query Editor`