![Harmony Core Logo](images/logo.png)

# Tutorial 4: Adding a Traditional Bridge Project

Adding Traditional Bridge to an existing solution typically involves adding a new traditional Synergy project to the solution, as well as adding code into several of the existing .NET projects in the solution, specifically the Services and Services.Controllers projects, and perhaps also the Services.Models project.

On the traditional Synergy side, a Traditional Bridge environment is usually implemented within a simple console application (DBR) that we refer to as the "Traditional Bridge host program." But you might also choose to organize and deploy some of the code via additional ELB projects. It really depends on how complex your environment is.

With this tutorial, the Traditional Bridge host program will

* listen for request messages from Harmony Core, sent via `standard in` (TT:).
* decode requests to determine which routine is to be called and to determine values for any inbound parameters.
* execute subroutines and functions as directed, passing all needed parameters.
* construct a suitable response message based on the return values and/or the value of any out parameters.
* send the response back to Harmony Core via `standard out` (TT:).

The format of the request and response messages is defined by a standard protocol called [JSON RPC 2.0](https://www.jsonrpc.org/specification). This mechanism is described in more detail in the [Dynamic Call Protocol](Dynamic-Call-Protocol) topic.

In this tutorial, the Traditional Bridge environment will be implemented on Windows and in the same solution as the Harmony Core services. But keep in mind that this is not a requirement. Traditional Bridge code can be built and run on Windows, UNIX, Linux, or OpenVMS.

## Add a TraditionalBridge Project and Code

1. Open a Windows command prompt and navigate to the directory with the `.sln` file for your Visual Studio solution.


2. Enter the following command to open the Harmony Core GUI tool:

   ```
   harmonycore gui
   ```

   A message will briefly display indicating that the solution is being loaded. 

3. When the "Loading solution" message disappears, select `Features > Add Traditional Bridge` from the menu. (Do not select the `Add Traditional Bridge and SMC` menu entry. We'll specify an SMC and set up xfServerPlus migration in a subsequent step.)

   A message will indicate that Traditional Bridge is being added to the solution. When this process is finished, click OK to close the message dialog.

4. Open your Harmony Core solution in Visual Studio, open Solution Explorer (if it's not already open). Notice that there is now a TraditionalBridge project with subfolders:

   ![TraditionalBridgeProject](images/TraditionalBridgeProject.png)

   And notice that Source > Bridge has Traditional Bridge library code, which is pre-written helper code to help with JSON data; to help receive, parse,, construct, and send JSON-RPC messages; and more   

   ![TraditionalBridgeLibraryCode](images/TraditionalBridgeLibCode.png)

Unless you have changed it since you followed the steps in [Building a Service from Scratch](Tutorial-02-01-Building-a-Service-From-Scratch), the .NET projects in your solution will be defaulting to being built for `Any CPU`.  However, the TraditionalBridge project that you just added defaults to being built for x86 (32-bit). We'll make sure the environment builds the code for x64 (64-bit):

5. In `Solution Explorer`, right-click on the main solution and select `Configuration Manager`. The Configuration Manager will open:

    ![Configuration Manager](images/ConfigurationManager.png)

6. Make sure the TraditionalBridge `Platform` is set to `x64` and the checkbox in the `Build` column is selected.

7. Change the `Active solution configuration` to `Release`, then once again make sure the TraditionalBridge `Platform` is set to `x64` and the checkbox in the `Build` column is selected.

8. Click the `Close` button to save your changes and close the dialog.

Your solution now has the basic scaffolding for Traditional Bridge. 

## Specifying an SMC and Enabling xfServerPlus Migration

Next, we'll set up xfServerPlus migration, which generates Traditional Bridge components from interface definitions in a Synergy method catalog (SMC). We'll start by creating a sample SMC with an interface that defines three methods:

9. In Solution Explorer, right-click the MethodCatalog folder (in the TraditionalBridge project), select `Add > Class`, select `XML File` in the Add New Item dialog, name the file `MethodDefinitions.xml`, and click `Add`. This will create a `MethodDefinitions.xml` file in the MethodCatalog folder.

10. Copy the following code and paste it into the file you just made, replacing the default code for the file.

```
 <?xml version='1.0'?>
 <component name="MethodDefinitions" repository="D:\HarmonyCoreProjectTemplates\ProjectTemplates\dotnet-new-harmonydemo-synergy\Repository\bin\Debug" smc="D:\HarmonyCoreProjectTemplates\ProjectTemplates\dotnet-new-harmonydemo-synergy\TraditionalBridge\MethodCatalog" smcrev="5">
   <structure name="Customers" size="161">
      <primarykey segments="1">
         <segment field="Customer_number"/>
      </primarykey>
   <field name="Customer_number" type="decimal" size="6">
      <comment>
         <line1>Customer number</line1>
      </comment>
   </field>
      <field name="Name" type="alpha" size="30">
         <comment>
            <line1>Customer name</line1>
         </comment>
      </field>
      <field name="Street" type="alpha" size="25">
         <comment>
            <line1>Street address</line1>
         </comment>
      </field>
      <field name="City" type="alpha" size="20">
         <comment>
            <line1>City</line1>
         </comment>
      </field>
      <field name="State" type="alpha" size="2">
         <comment>
            <line1>State</line1>
         </comment>
      </field>
      <field name="Zip_code" type="decimal" size="9">
         <comment>
            <line1>Zip code</line1>
         </comment>
      </field>
      <field name="Contact" type="alpha" size="25">
         <comment>
            <line1>Contact name</line1>
         </comment>
      </field>
      <field name="Phone" type="decimal" size="10" heading="Phone Number">
         <comment>
            <line1>Phone number</line1>
         </comment>
      </field>
      <field name="Fax" type="decimal" size="10" heading="Phone Number">
         <comment>
            <line1>Fax number</line1>
         </comment>
      </field>
      <field name="Favorite_item" type="decimal" size="6">
         <comment>
            <line1>Customers favorite item</line1>
         </comment>
      </field>
      <field name="Payment_terms_code" type="alpha" size="2">
         <comment>
            <line1>Payment terms code</line1>
            </comment>
      </field>
      <field name="Tax_id" type="decimal" size="9">
         <comment>
               <line1>Customers tax ID number</line1>
         </comment>
      </field>
      <field name="Credit_limit" type="decimal" size="7" precision="2">
         <comment>
            <line1>Credit limit</line1>
         </comment>
      </field>
   </structure>
   <interface name="BridgeMethods">
      <method name="AddTwoNumbers" id="AddTwoNumbers" routine="AddTwoNumbers" elb="EXE:BridgeMethods">
         <comment>
            <line1>Add two numbers</line1>
         </comment>
         <param name="number1" type="decimal" size="28" precision="10">
            <comment>
               <line1>First number</line1>
            </comment>
         </param>
         <param name="number2" type="decimal" size="28" precision="2">
            <comment>
               <line1>Second number</line1>
            </comment>
         </param>
         <param name="result" type="decimal" size="28" precision="10" dir="out">
            <comment>
               <line1>Resulting number</line1>
            </comment>
         </param>
      </method>
      <method name="GetEnvironment" id="GetEnvironment" routine="GetEnvironment" elb="EXE:BridgeMethods">
         <comment>
            <line1>Get environment string</line1>
         </comment>
         <methodresult type="string" size="0">
            <comment>
               <line1>Returned environment string</line1>
            </comment>
         </methodresult>
      </method>
      <method name="GetLogicalName" id="GetLogicalName" routine="GetLogicalName" elb="EXE:BridgeMethods">
         <comment>
            <line1>Get a logical names value</line1>
         </comment>
         <methodresult type="string" size="0"/>
         <param name="aLogicalName" type="string" size="0">
            <comment>
               <line1>Logical name</line1>
            </comment>
         </param>
      </method>
   </interface>
</component>
```

11. Save the `MethodDefinitions.xml` file.

12. In the Harmony Core GUI tool, select `Features > Enable SMC Import` from the menu.

13. In the Load SMC dialog, navigate to the MethodCatalog folder--i.e., in the lower pane of the dialog, double-click `/TraditionalBridge`, and then double-click `/MethodCatalog`. Then select the SMC you just created (`MethodDefinitions.xml`) and click `Open`.

14. A message box will open indicating that the SMC has been selected. Click `OK` to close the message and select `File > Quit` from the menu to close the Harmony Core GUI tool.

***
> Next topic: [Add Traditional Bridge Library Code](Tutorial-04-03-Add-Traditional-Bridge-Library-Code)
***