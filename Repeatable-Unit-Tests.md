![Harmony Core Logo](images/Harmony-Core-Logo-Horizontal-Color_whitebackground.jpg)

# Repeatable Unit Tests

Successful repeatable unit tests require data that is the same with each run, as well as test constants (key values) that are used with every run. Solutions created from the [harmony core solution templates](Solution-Templates) include functionality that makes it easy to create a unit test project (see [Unit Testing](Unit-Testing)) and functionality that makes it easy to set up data and constants for repeatable unit testing.

### Using "Enable test file creation"
With a solution created from the harmonycore template, the easiest way to ensure that unit tests are repeatable is to instruct Harmony Core to rebuild the data prior to each unit test run. You can do this by setting the **Enable test file creation** option on the **OData** tab of the [CLI Tool](Harmony-Core-CLI-Tool). This option replaces the data files in the directory specified by `DATA_FOLDER` in [UserDefinedTokens.tkn](Code-Generation#user-defined-tokens-file). 
Note that this option requires both a `.txt` file and an XDL file for each data file. 

### Restoring Valid Data
As part of your build, you can copy test-ready versions of your ISAM files to the folder specified by `DATA_FOLDER` in [UserDefinedTokens.tkn](Code-Generation#user-defined-tokens-file). Because `DATA_FOLDER` is used for a hierarchical search that starts from the current working directory, it is best to create a folder with the specified name in the `Services.Test` folder and then copy test-ready data (ISAM files) to that folder with each build. (The `Services.Test` folder is created by GodeGen when the **Enable test file creation** option is enabled.) If the data folder is in `Services.Test`, your web service won’t use that data for production operations.

### Establishing Test Constants
Along with data that is always the same, repeatable unit tests require test constants—i.e., a set of key values that can be used repeatedly to verify that relations and operations are working correctly. These are supplied by `TestConstants.Values.dbl`, which is created by CodeGen in the `Services.Test` directory if the **Enable test file creation** option is set in the CLI Tool. This file is generated the first time you generate unit tests, but once this file has been edited, it will not be generated again (i.e., your changes won't be overwritten). As generated, `TestConstants.Values.dbl` has meaningless default values. You must replace the default values with values that work for your data, and you must maintain this file. 

