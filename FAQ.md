This area is dedicated to frequently asked questions about the connector and goes into detail about some of its features.

**question:** I'm testing out creating new work items from emails. When work items get created, they don't have attachments despite the email having them. And/or the email itself gets attached but not its attachments.


a: By default the connector _will not_ add attachments less than or equal to 25kb. This can be changed near the top of the configuration.



**question:** I've turned on suggesting request offerings via the Cireson Portal to our end users and the connector seems to take longer to execute/process. Is there any way to speed this up?


a: Yes. As of this writing and Cireson Portal 8.x - the Stored Procedure in the ServiceManagement database that returns request offerings does so _with _the base64 image data. This adds some weight to the call so it's recommend to modify this stored procedure as described here - https://community.cireson.com/discussion/3468/light-weight-version-of-api-getservicecatalog#latest