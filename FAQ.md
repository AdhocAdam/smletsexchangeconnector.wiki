## What is your affiliation with Microsoft, Cireson, and/or other 3rd parties? ##

Customer of said products/vocal supporter of Service Manager and the larger System Center suite.

## Is this script/runbook supported by Microsoft, Cireson, and/or other 3rd parties? ##

No (certainly not directly). This script is comprised of the Microsoft Active Directory module, Exchange Web Services API, Cireson Web API, core PowerShell cmd-lets, Mimekit, and SMLets. The SMlets module and MimeKit assembly are open source, community driven projects with no official support from anyone other than the community itself.

## I'm testing out creating new work items from emails. When work items get created, they don't have attachments despite the email having them. And/or the email itself gets attached but not its attachments. ##

By default the connector _will not_ add attachments less than or equal to 25kb. This can be changed near the top of the configuration.


## I've turned on suggesting request offerings via the Cireson Portal to our end users and the connector seems to take longer to execute/process. Is there any way to speed this up? ##

Yes. As of this writing and Cireson Portal 8.x - the Stored Procedure in the ServiceManagement database that returns request offerings does so _with_ the base64 image data. This adds some weight to the call so it's recommend to modify this stored procedure as described here - https://community.cireson.com/discussion/3468/light-weight-version-of-api-getservicecatalog#latest. This modification is supported by Cireson, would have to be applied after every portal upgrade, and does nothing more than remove the base64 image data from being returned through the API call.

## Where could I find out some more information about this thing? ##

Presentation at the November 2017 CSMUG Meeting [here](https://youtu.be/zy-1MX71Pjs?t=1h1m58s) on YouTube  
System Center Noise blog March 2018 interview [here](https://systemcenternoise.wordpress.com/2018/03/16/custom-open-source-exchange-connector-for-scsm/)  
Cireson blog post [Cireson Support Deploys Open Source SMLets Based Exchange Connector](https://cireson.com/blog/cireson-support-deploys-open-source-smlets-based-exchange-connector/)

## How often are updates published? ##

About every 2-3 months. Any core feature bugs identified/raised are addressed as soon as possible.

## What's an easy way to upgrade OR see what's changed between my connector and the one I just downloaded? ##

Check out the SMLets Exchange Connector blogpost [here](https://adhocadam.github.io/smletsexchangeconnector/upgrading-the-connector/) on the topic.

## This Azure Cognitive Services functionality sounds fancy. How can I get an idea of how it would have performed? ##

We can do you one better. Not only is there a way to see what ACS would have suggested for Request Offerings or Knowledge Articles, you can also test to see how this would have worked if it wasn't turned on giving you the ability to compare the results between the two. Check it out [here](https://adhocadam.github.io/smletsexchangeconnector/What-Suggested-Knowledge-Articles-Request-Offerings-WOULD-have-been-sent/).

## I have an idea and/or code I'd like to contribute. Can I? ##

Absolutely. You can raise an Issue on the GitHub repo which will be reviewed (bug, feature request, etc.) or you can Fork the repository into your own account. Then you can edit the connector as you so choose followed by submitting a Pull Request back to the repo here. This allows the merge of sorts to get involved with development. If you need further instruction check out the [SMLets Exchange Connector blog](https://adhocadam.github.io/smletsexchangeconnector/I-want-to-contribute-but-I-have-no-idea-how-to-use-GitHub/)