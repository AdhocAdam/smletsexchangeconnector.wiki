# This walkthrough is currently in development

In order to use this feature, the following conditions must be met:
* You are using the Cireson Portal
* You are licensed/paying for the Cireson Portal (APIs will not work without a valid license)
* You are using the Cireson HTML Knowledge Base


**General**  
Once the SMLets Exchange Connector has been configured to process email, additional configuration will enable you to leverage your Cireson investments by suggesting relevant Request Offerings and/or Knowledge Articles to the Affected User (From) on the portal when New Work Items are created. Depending on which version of the connector you are using (v1 or v2), configuration will be ever so slightly different.


**Version 1.x**  
In the pure PowerShell based connector (v1), configuration takes places across the following variables.
```powershell
$searchCiresonHTMLKB = $false
$numberOfWordsToMatchFromEmailToRO = 1
$numberOfWordsToMatchFromEmailToKA = 1
$searchAvailableCiresonPortalOfferings = $false
$enableSetFirstResponseDateOnSuggestions = $false
$ciresonPortalServer = "https://portalserver.domain.tld/"
$ciresonPortalWindowsAuth = $true
$ciresonPortalUsername = ""
$ciresonPortalPassword = ""
...
$htmlSuggestionTemplatePath = "c:\smletsexchangeconnector\htmlEmailTemplates\"
```

**Version 2.x**  
In the Settings MP (v2), configuration takes place in the Administration -> Settings -> SMLets Exchange Connector UI. Like the version before it, head first into "DLL" and define the path to the HTML Templates. Then head into the "Cireson" tab and define the settings similar to the above (v1).