![Harmony Core Logo](images/logo.png)

# Exposing Endpoints for Traditional Bridge Routines 

You're almost there, only two more steps to go, the next of which is to actually expose your Traditional Bridge routines as endpoints of your web service. 

There are several ways that you might choose to do this, depending on what your routines do, and how they may or may not relate to existing functionality exposed by existing controllers in your service.

For example, if your service is exposing OData endpoints for Orders, and your Traditional Bridge routines also expose functionality related to Orders, you may choose to expose them via custom endpoint methods on your existing OrdersController class.

But it may be that your Traditional Bridge functions are not related to other controllers in your service. In that case, it probably makes sense to simply add a new custom controller class. That's the approach we'll take here.

## Add a Custom Controller Class

1. In `Solution Explorer`, right-click on the `Services.Controllers` class and select `Add > Class`.

2. Name the new class source file `TraditionalBridgeController.dbl` and click the `Add` button.

3. Copy and paste the following code into the new class, replacing the default code:

   ```
   ;;*****************************************************************************
   ;;
   ;; Title:       TraditionalBridgeController.dbl
   ;;
   ;; Description: WebAPI controller to expose example Traditional Bridge Routines
   ;;
   ;;*****************************************************************************

   import Microsoft.AspNetCore.Authorization
   import Microsoft.AspNetCore.Mvc
   import Microsoft.Extensions.Configuration
   import Microsoft.Extensions.Options
   import Newtonsoft.Json
   import System
   import System.Collections.Generic
   import System.Linq
   import System.Text
   import System.Threading.Tasks

   import Services.Controllers
   import Services.Models

   namespace Services.Controllers

       {Authorize}
       {Route("TraditionalBridge")}
       public partial class TraditionalBridgeController extends ControllerBase

           ;; Services provided via dependency injection
           private _TraditionalBridgeService, @TraditionalBridgeService

           public method TraditionalBridgeController
               aTraditionalBridgeService, @TraditionalBridgeService
           proc
               _TraditionalBridgeService = aTraditionalBridgeService
           endmethod



       endclass

   endnamespace

   ```

***
> Next topic: [Configure Traditional Bridge Environment](Tutorial-04-10-Configure-Traditional-Bridge-Environment)
***