**Configuring for Multiple Inboxes (Email Redirection, not Forwarding)**

Apart from the numerous features the SMLets Exchange Connector features over the stock connector, a huge one introduced by [TomH-OpsDev](https://github.com/TomH-OpsDev) is the ability for the connector to process several different inboxes as though they were a _single_ inbox. This not only results in a significant performance gain for core SCSM, but the connector can also apply unique templates to redirected mail all in a single connector. Fortunately, this is relatively easy to setup with some Active Directory based PowerShell.

For those looking to understand the technical email hair being split:
- **Forwarding** places a "FW:" in the subject of the email. The mailbox it was forwarded to, when opened sees that the Sender is the address it was Forwared from and _not_ the original Sender. This provides a visible audit trail in the message. This is fundamentally no different than forwarding an email chain in a mail client.
- **Redirection** sends the email to the destination _as though_ it is where the Sender originally sent it to. The receiver views the email as though it was addressed directly to them. This provides no visual or technical indication that redirection took place.

In the following example, we're going to redirect mail from the secondaryMailbox@company.com (whose AD username is secondaryMailboxUserName) by setting the account's "Target Address" property to our primary Service Manager workflow email address.

```powershell
$secondaryMailbox = Get-ADUser -identity secondaryMailboxUserName -Properties *
$secondaryMailbox.targetAddress="service.manager@domain.tld"
Set-ADUser -instance $secondaryMailbox
```

Then in the SMLets Exchange Connector's v1.x's configuration...

```powershell
$Mailboxes = @{
    "secondaryMailbox@company.com" = @{"DefaultWiType"="IR";"IRTemplate"="Email Template";"SRTemplate"="My SR Template";"PRTemplate"="My PR Template";"CRTemplate"="My CR Template"};
}
```
_In v2.x and v3.x, mailboxes are configured through the Settings UI in the SCSM Admin pane._

It's through the $Mailboxes variable you're able to define multiple inboxes and their respective templates. You are free to add as _many_ redirected inboxes as you'd like into a single connector.

**Using Exchange Server Mail Flow Rules**  
For a less PowerShell oriented configuration, you can also use Mail Flow Rules in Exchange. Take the following example, a Rule is created that anytime a message is sent to "hr@lab.lcl" the message is redirected to "service.desk@lab.lcl". Just substitute the mailboxes used here given your own configuration.

* 1\. Head over to your Exchange Admin portal
* 2\. Go to "Mail Flow"
* 3\. Go to "Rules"
* 4\. Click the + to create a new Rule
* 5\. Give the rule a name, such as "Redirect HR to Service Desk"
    * 5.1\. Apply this rule if...The recipient is "hr@lab.lcl"
    * 5.2\. Do the following...Redirect the message to "service.desk@lab.lcl"

![Exchange Mailflow Rule for multi-mailbox configuration](https://github.com/AdhocAdam/smletsexchangeconnector/blob/dev-3.x-wiki/ConfigurationScreenshots/MultiMailbox/redirect.png)


