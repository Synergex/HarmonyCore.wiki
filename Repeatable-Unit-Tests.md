Successful repeatable unit tests require data that is the same with each run, as well as test constants (key values) that are used with every run. Solutions created from the [harmonycore template](Development-Solution) include functionality that makes this easy. To set up data and constants for testing:

* Restore test-ready data by using the ENABLE_CREATE_TEST_FILES option or by copying data with each build. See [Using ENABLE_CREATE_TEST_FILES](#using-enable_create_test_files) and [Restoring Valid Data](#restoring-valid-data) below.
* Set up test constants. See [Establishing Test Constants](#establishing-test-constants) below.

### Using ENABLE_CREATE_TEST_FILES
With a solution created from the harmonycore template, the easiest way to ensure that unit tests are repeatable is to instruct Harmony Core to rebuild the data prior to each unit test run. You can do this by uncommenting the following CodeGen setting in [regen.bat](Code-Generation): 

```
    set ENABLE_CREATE_TEST_FILES=-define ENABLE_CREATE_TEST_FILES
```

This option replaces the data files in the directory specified by `DATA_FOLDER` in [UserDefinedTokens.tkn](Code-Generation#user-defined-tokens-file). 
Note that this option requires both a .txt file and an XDL file for each data file. 

### Restoring Valid Data
As part of your build, you can copy test-ready versions of your ISAM files to the folder specified by `DATA_FOLDER` in [UserDefinedTokens.tkn](Code-Generation#user-defined-tokens-file). Because `DATA_FOLDER` is used for a hierarchical search that starts from the current working directory, it is best to create a folder with the specified name in the Services.Test folder and then copy test-ready data (ISAM files) to that folder with each build. (The Services.Test folder is created by GodeGen when the `ENABLE_UNIT_TEST_GENERATION` option is set in [regen.bat](Code-Generation).) If the data folder is in Services.Test, your web service won’t use that data for production operations.

### Establishing Test Constants
Along with data that is always the same, repeatable unit tests require test constants—i.e., a set of key values that can be used repeatedly to verify that relations and operations are working correctly. These are supplied by TestConstants.Values.dbl, which is created by CodeGen in the Services.Test directory if the `ENABLE_UNIT_TEST_GENERATION` option is set in  [regen.bat](Code-Generation). This file is generated the first time you generate unit tests, but once this file has been edited, it will not be generated (i.e., your changes won't be overwritten). As generated, TestConstants.Values.dbl has meaningless default values. You must replace the default values with values that work for your data, and you must maintain this file. 

