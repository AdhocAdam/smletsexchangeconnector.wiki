_in progress for v3.0_

With the New-SMEXCOEvent function, you can get detailed logging events on several aspects of the connector. In addition, you can also introduce your own logging wherever you want in the connector, define it's event criteria, and then choose via the Settings UI how detailed you want to log (if at all).

## Logging Levels for the connector
* 0 - off. no logging is performed
* 1 - Information
    - Shows how many messages there are to process in the current loop
    - shows new users need to be created for the new work item
    - shows meetings are processed against work items
    - shows when Regex patterns are matched to override default work item type creation (i.e. create an IR instead of a default SR)
* 2 - Information + Warnings
    - If File Attachments or Work Items can't be found through Verify-WorkItem
* 3 - Information + Warnings + Critical
    - Logs if there are issues connecting to Exchange
* 4 - Information + Warnings + Critical + Verbose
    - Show when work items are created/updated
    - Shows the [action] to be taken during Updates or the Comments left
    - shows when emails are sent from the workflow account (i.e. suggestion KA or RO)


## Connector Events
### New-WorkItem
