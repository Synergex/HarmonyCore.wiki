![Harmony Core Logo](images/logo.png)

Solutions created from the [harmonycore template](Development-Solution) include CodeGen templates that generate a number of files: model class files, metadata files, etc. Avoid editing these generated files. Instead, if you need to change the functionality provided by one of these files, do one of the following:

* Change the CodeGen template (.tpl file) that creates the file and then run [CodeGen](#Code-Generation). If you change a CodeGen template, be sure to submit a GitHub pull request for that file ([github.com/synergex/harmonycore/pulls](https://github.com/synergex/harmonycore/pulls)) or contact us and let us know what you changed.

* Write a [partial class](https://www.synergex.com/docs/#lrm/lrmChap4CLASSENDCLASS.htm?Highlight=partial) in a separate file. Whenever customization may be needed for logic in a generated file, there is a [partial method](https://www.synergex.com/docs/#lrm/lrmChap4METHODENDMETHOD.htm?Highlight=partial). You can add your own logic by writing a partial class in a separate file (in the same project), so it won't be overwritten when you run CodeGen.

If  you never directly edit generated files, you'll be able to regenerate these files at any time without losing any code you've written. This will enable you to keep your application up to date with the latest CodeGen template changes and improvements. If a CodeGen template changes, you can simply download the updated template, copy it to your solution, and regenerate.