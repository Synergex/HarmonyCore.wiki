![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Traditional-Synergy-Endpoints) | [Next Topic>](Isolating-Code)

# Stored Procedure Routing

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

Thus far all of the endpooints and functionality that we have exposed from our service has been based on simple data-related endpoints. We have build a fairly powerful REST service, but it is entirely based on pre-defined rules and conventions, and on automatically generated code.

While the functionality of our service is impressive, and may completely satisfy the requirements of some applications, it is likely that it will be necessary to expose hand-crafted custom functionality.

There are several ways of adding custom coded functionality in a Harmony Core environment, one of which is the "Stored Procedure" or "SPROC" mechanism, and that is what we'll use here.

The "SPROC" mechanism enables arbitrary code in the public methods of a class to be exposed as web service operations. In order to enable this functionality classes containing such functionality are decorated with a `{Controller}` attribute.

First off we need to make a change to our Startup class to enable the use of SPROC support:

139. Edit `regen.bat` then locate and un-comment the `ENABLE_SPROC` option.

140. Type `Ctrl + S` to save changes.
     
141. From the Visual Studio menu select `Tools > Generate Code`.

Enabling this option caused one additional line of code to be inserted into the Startup class:

![Custom Code Routing](/images/CustomCodeRouting.png)

This code extends the Web API routing rules by adding a mechanism to route inbound requests directly to methods in classes thatn are decorated with a `{Controller}` attribute.

The project template that we used to create the solution that we are curently working in included a sample class containing code that can be exposed via the "SPROC" mechanism, but that source file was set to not be compiled. We need to change that now.

145. In `Solution Explorer` right-click on the `Services` project and select `Unload Project`.
     
146. Right-click on the `Services` project again and select `Edit Services.synproj`.

147. Locate the project file entry for the file CustomFunctionality\OrdersMethods.dbl, which will look like this:

```
    <None Include="CustomFunctionality\OrdersMethods.dbl" />
```

148. Change the line so that the file is included in the build, like this:

```
    <Compile Include="CustomFunctionality\OrdersMethods.dbl" />
```

149. In `Solution Explorer` right-click on the `Services` project one more time and select `Reload Project`.
     
150. When prompted to close the open document, click `Yes`.
     
151. When prompted to save changes, click `Yes`.

> ***Note:** We would generally change the build action of a file via the Properties window, in this case changing the value of the Build Action property from None to Compile. Unfortunately, at the time of writing, there are some issues in this area in Visual Studio and we were finding that changes to the project file via the Properties window were not being reliably saved. This is why we just edited the project file manually!*

We need to make one more change in order to enable the "SPROC" routing support:

152. Edit `StartupCustom.dbl` and remove the comment character from this statement:

```
    services.TryAddEnumerable(ServiceDescriptor.Singleton<IActionInvokerProvider, HarmonySprocActionInvokerProvider>())
```

153. Type **`Ctrl + Shift + B`** to build the solution then check the **`Output`** window and verify that the build was successful.

126.	Press **`F5`** to start the hosting application.

You should now be able to use **`Postman`** to test the new custom operation. You can do this by:

128. Importing annother Postman file named `Harmony Core Custom Functionality.postman_collection.json` which you will find in your main `HarmonyCoreWorkshop` solution directory.

You will find that a new test collection is created, containing two tests.

![Create New OrderTests](/images/CreateNewOrderTests.png)

The `Create New Order (Method)` test calls the CreateNewOrder method in the OrdersMethods class via the SPROC routing convention. If you examine the request body of this test you will notice that the JSON data being pased to the method includes both a new order, and two new order items:

![Create New Order](/images/CreateNewOrder.png)

The structure of this data coresponds to the parameters defined in the CreateNewOrder method.

![Create New Order Parameters](/images/CreateNewOrderParameters.png)

129. Execute the test. You should see a response like this:

![Create New Order Result](/images/CreateNewOrderResult.png)

Notice that the HTTP response code is **`200 OK`** which indicates a successful completion of the method, and that the response from the method includes the value **`11`**; which is the order number associated with the newly created order.

130. The second test named **`Read Order and Items`** is pre-configured to retrieve order 11, so go ahead and **`execute`** it. You should see the order successfully retrieved, like this:

![Create New Order Confirmation](/images/CreateNewOrderConfirmation.png)

131. Close the self-host program.

---

[<Previous Topic](Traditional-Synergy-Endpoints) | [Next Topic>](Isolating-Code)

---