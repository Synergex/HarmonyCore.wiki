### ENABLE_CREATE_TEST_FILES
The simplest way to ensure you have repeatable unit tests is to rebuild the data prior to each unit test run. In a generated environment this is accomplished by setting `ENABLE_CREATE_TEST_FILES` inside your regen.bat. This requires that you have an [FDL file](https://www.synergex.com/docs/#lrm/lrmChap4FDL.htm?Highlight=fdl) along with a .txt file that contains sample data to be loaded into your unit test environment. 

### Restore known good data
As part of your build, you can copy known good versions of the isam files to your `DATA_FOLDER`. Because the `DATA_FOLDER` search is hierarchical, it will find the closest to the current working directory, so you just need to copy from your actual folder to one inside the Services.Test folder, on each build.

### Update Test Constants
Repeatable successful unit tests require data that is always the same, along with a set of keys that can be used repeatedly to verify that all relations and operations are working appropriately. These keys are supplied by Services.Test\TestConstants.Values.dbl. This file is generated the first time in order to give you a skeleton, but must be maintained by hand after that.