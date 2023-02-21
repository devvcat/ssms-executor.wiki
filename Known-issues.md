[The 'ExecutorPackage' package did not load correctly](#the-executorpackage-package-did-not-load-correctly)

[~~Hardcoded key binding~~](#hardcoded-key-binding)


***


### The 'ExecutorPackage' package did not load correctly
After installation of the `SSMS Executor` extension on SSMS 2014/6/7, the following warning is displayed:

![image](https://user-images.githubusercontent.com/16592863/220280879-7b47b7ce-a296-47e3-b376-327bc594ae7b.png)

* Click 'No' and restart SSMS

### Hardcoded key binding
* ~~Change the key binding in `ExecutorPackage.vsct' and re-compile the project~~
* Key mapping can now be changed from `Tools/Options/Keyboard`

![image](https://user-images.githubusercontent.com/16592863/220279759-60e717f6-a89a-48a2-837c-558967a81720.png)

Search for commands:

```
Tools.ExecuteStatement
Tools.ExecuteInnerStatement
```

Make sure to assign the new shortcuts in `SQL Query Editor` space.