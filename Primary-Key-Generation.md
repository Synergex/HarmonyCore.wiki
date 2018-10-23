![Harmony Core Logo](/images/logo.png)

# Primary Key Generation

The body of a POST to create a new record wont contain the primary key. If it does contain the primary key, you would instead use PUT. So for POST it has to come from somewhere. We’ve created an IPrimaryKeyFactory that is extremely generic and an abstract class, RecordPrimaryKeyFactory, that does most of the work for how we think most customers generate keys. Still within that there is some variance, and at least a little bit of the code has to be written by hand. So we’ve implemented one scenario [here](https://github.com/Synergex/HarmonyCore/blob/master/Services/PrimaryKeyGenerator.dbl)

The central idea for this scenario, is that the customer has a file (in our case a relative file) that contains the next record key for each file type. The recno that represents each file type is of course user defined. So in our case we just have some plain synergy io operations with manual locking turned on that allows us to handle multiple record creations in a single transaction.

The word transaction is used intentionally here, the EF provider as it stands offers ReadUncommited level transaction isolation so key generation needs to at least offer that. We're very close to ReadCommited, record create isn’t currently isolated enough. We have a plan for an enhancement to SDBMS to get it the rest of the way there. The design on the primary key generator is one stepping stone in the path to ACID, but it should not place onerous requirements on the implementer.
