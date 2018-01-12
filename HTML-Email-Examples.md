### When building notifications for SCSM or SCO, you can save some time by embedding MAILTO links into HTML based emails. Thereby introducing single click links to generate well formatted replies to be handled by the connector. Here are some examples to leverage with the SMLets Exchange Connector.

[take]

`You can <a href="mailto:email@domain.com?subject=[$Context/Property[Type='CustomSystem_WorkItem_Library!System.WorkItem']/Id$]&body=By sending this email, I'm going to [take] this and assign it to myself.">take</a> this Work Item for yourself.<br />`
