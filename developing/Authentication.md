![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Isolating-Code) | [Next Topic>](Endpoint-Authorization)

# Authentication

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

* User authentication
* Role-based authorization on controllers & methods
* Role-based authorization on field / property visibility

139.	Edit `regen.bat` and remove the comment from the `ENABLE_AUTHENTICATION` and `ENABLE_FIELD_SECURITY` options

140.	Generate code

141.	Change the Build Action property to Compile for PrimaryKeyGenerator.dbl and StartupCustom.dbl

142.	Build

143.	Start IdentityServer (it runs in IIS Express)

144.	Start Services.Host project

145.	Start PostMan

146.	Use Get Access Token (Jodah) and copy JWT

147.	Edit collection properties, variables,  and paste the JWT into the CurrentValue field for AccessToken.

148.	Test any operation, all should fail with 401 (unauthorized)

149.	Change request authorization to Bearer Token and notice the value comes from the AccessToken variable.

150.	Operations should now work.

151.	Stop the server
Now we’ll restrict create, update and delete operations only to users in the Manager role (which Jodah is not)

152.	Edit UserDefinedTokens.tkn and uncomment the 5 ROLES_ values:

            <ROLES_GET>Employee,Manager</ROLES_GET>
            <ROLES_POST>Manager</ROLES_POST>
            <ROLES_PUT>Manager</ROLES_PUT>
            <ROLES_PATCH>Manager</ROLES_PATCH>
            <ROLES_DELETE>Manager</ROLES_DELETE>

153.	Save the file

154.	Generate code

155.	Examine a controller

Endpoints now have Authorize attributes too.

156.	Build and start the server

157.	Have Jodah try to delete something – fails

158.	Get JWT for Manny and update the AccessToken variable

159.	Try delete again. Should work now

160.	Stop server

---

[<Previous Topic](Isolating-Code) | [Next Topic>](Endpoint-Authorization)

---