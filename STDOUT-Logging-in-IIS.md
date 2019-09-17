![Harmony Core Logo](images/logo.png)

Follow these steps to enable the logging of STDOUT messages when running under IIS:

1. Go to the folder where your application is deployed to and create a **logs** folder inside that folder.

2. Edit the **web.config** file that is provided by the publish mechanism and edit the **<aspNetCore>** token by changing the value of **stdoutLogEnabled** from **false** to **true**.

Theoretically IIS should restart your application when it sees the web.config file change, but if you don't see logging enabled then try manually restarting the IIS application and applicaiton pool.

**Note:** We have now modified the default Harmony Core project templates to cause the logs folder to be created automatically during a publish, so depending on the version of the project templates that were used to create your project you may find that the folder already exists.
