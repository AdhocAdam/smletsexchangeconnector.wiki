The Custom Events script [smletsExchangeConnector_customEvents.ps1](https://github.com/AdhocAdam/smletsexchangeconnector/blob/primary/smletsExchangeConnector_customEvents.ps1) is an optional addon to the SMLets Exchange Connector that allows you further customize the connector _without_ having to manage your changes through connector upgrades. Custom Events is a script comprised of several functions that when Custom Events are enabled, allows the connector to call said functions as mail processing occurs such as:

* Invoke-BeforeProcessAppointment
* Invoke-AfterCreateIR
* Invoke-BeforeUpdateAnyWorkItem
* Invoke-AfterUpdateRA
* Invoke-AfterAcknowledge
* Invoke-AfterRejected
* Invoke-BeforeAttachFiles

**_NOTE:_** The use of Custom Events while powerful, if configured incorrectly can lead to the connector not correctly processing messages. It is strongly advised that usage of Custom Events make use of proper error handling (e.g. try/catch) and the New-SMEXCOEvent function for logging of your own events within the connector. You can read more about this function on the wiki [here](https://github.com/AdhocAdam/smletsexchangeconnector/wiki/Logging).

## **Enabling Custom Events**

Starting with v2.x of the connector you can configure Custom Events through the Settings UI. To do so, head over to the DLL form within the Settings UI. Then in the Custom Events Path, you must Dot Source the location of the custom events script. For example:

. C:\pathtoevents\smletsExchangeConnector_customEvents.ps1

**NOTE:** The leading dot + space matters! Dot Sourcing allows the SMLets Exchange Connector PowerShell to load custom events within the current context of the script's execution. Thus enabling use of variables contextually when your Custom Events are called. You can read more about dot sourcing [here](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_operators?view=powershell-7.1#dot-sourcing-operator-).

## **Invoke-AfterTake**
### _Notifying your peers that you invoked Take_

For example, let's say you want to notify the members of a Support Group _after_ someone Takes a Work Item. You can introduce the following PowerShell inside that function. Since the function occurs within the context of the connector's _Update-WorkItem_ function all of the variables are there for use. Examples of further customization could be things like introducing a custom HTML template that is called to maintain consistency with the look of your notifications.

```powershell
function Invoke-AfterTake
{
    switch ($wiType)
    {
        "ir" {$supportGroupEnumToNotify = $workItem.TierQueue.Id}
        "sr" {$supportGroupEnumToNotify = $workItem.SupportGroup.Id}
        "ma" {$supportGroupEnumToNotify = $workItem.$prSupportGroupPropertyName.Id}
        "cr" {$supportGroupEnumToNotify = $workItem.$crSupportGroupPropertyName.Id}
        "pr" {$supportGroupEnumToNotify = $workItem.$maSupportGroupPropertyName.Id}
    }

    $currentSupportGroupId = Get-SCSMEnumeration -id $supportGroupEnumToNotify @scsmMGMTParams | select-object id -ExpandProperty id
    if ($currentSupportGroupId)
    {
        $mapCls = Get-SCSMClass -Name "Cireson.SupportGroupMapping" @scsmMGMTParams
        $supportGroupMapping = Get-SCSMObject -Class $mapCls -Filter "SupportGroupId -eq '$currentSupportGroupId'" @scsmMGMTParams
        $scsmADGroup = Get-SCSMObject -Id $supportGroupMapping.AdGroupId @scsmMGMTParams
        $scsmEmailObject = Get-SCSMRelatedObject -SMObject $scsmADGroup | Where-Object {$_.ChannelName -eq "SMTP"}

        Send-EmailFromWorkflowAccount -toRecipients $scsmEmailObject.TargetAddress -subject "[$($WorkItem.id)] was taken" -body "<b>$($WorkItem.Id)</b> was taken by $($commentLeftBy.DisplayName)" -bodytype "Text"
    }
}
```

## **Invoke-ValidDigitalSignatureAction**
### _Ping a computer, Restart a Service, Trigger an Anti-Virus scan, and Email the Results_

If you're processing digitally signed emails, you can now go one step further by placing the [pwsh] keyword in the subject and editing this function to your needs. This means you could introduce an entire subroutine of email processing based on the sender since their identity can be cryptographically proven. This opens the door to the most granular level of email parsing possible and no less one that is maintained throughout upgrades. This includes but is not limited to offering specific teams the ability to invoke custom written PowerShell seen here, Webhooks, Rest APIs, SCSM/SCOM/SCCM actions, and optionally return results via email through the connector's Send-EmailFromWorkflowAccount function.

In the following examples standard PowerShell is executed, results filtered down with a Select-Object, and then converted to an HTML table with a border. Perfect for returning a well formatted email back to the sender.

```powershell
function Invoke-ValidDigitalSignatureAction
{
    switch ($email.From)
    {
      "sales@yourvendor.tld" {<# do stuff #>}
      "SpecificLevel3Tech@corp.tld" {
        switch -Wildcard ($email.Body)
        {
          "*restart service*" {<# do stuff #>}
          "ping*" {
              #email reads: ping device58793
              $deviceToPing = $email.Body.Split(" ").Trim()
              $pingResult = (Test-Connection $deviceToPing[1] | Select PSComputerName, Address, ProtocolAddress, ResponseTime | ConvertTo-HTML -Fragment) -replace "<table>", "<table border='1'>" -join ""
              Send-EmailFromWorkflowAccount -to $email.From -subject "Ping results" -body $pingResult -bodytype "HTML"
             }
        }
      }
      "devops@corp.tld" {
        switch -Wildcard ($email.Body)
        {
          "scan*" {<# do stuff #>}
          "firewall*" {<# do stuff #>}
          "*webhook*" {<# do stuff #>}
          "top5proc*" {
              #email reads: top5proc server19
              $machine = $email.Body.Split(" ").Trim()
              $highestMemoryProcesses = (Get-Process -computername $machine[1] | Sort-Object WS -descending | Select-Object -first 5 pm, ws, cpu, id, processname | ConvertTo-HTML -Fragment | ConvertTo-HTML -Fragment) -replace "<table>", "<table border='1'>" -join ""
              Send-EmailFromWorkflowAccount -to $email.From -subject "Top 5 Highest Consuming Memory on $($machine[1])" -body $highestMemoryProcesses -bodytype "HTML"
          }
        }
      }
    }
}
```

## **Invoke-CustomRuleAction**
### _Sync a vendor's ticketing system, external alerting tool, manage Invoices/Purchase Orders, etc._

With v4+ of the connector you can introduce Custom Rules to process emails that **do not match** known SCSM Work Item patterns to create or update Work Items _or_ Configuration Items. Read more over here on [Integrating External Ticketing Systems](https://github.com/AdhocAdam/smletsexchangeconnector/wiki/Integrating-External-Ticketing-Systems)

## **Invoke-AfterApproved**
### _Raise the Priority of a subsequent Activity_

With v5+ of the connector you could use multiple keywords to trigger actions after a Review Activity has been approved based on the choice of keyword. Take the following example wherein the Approved Keyword has been set to "expedite,approved" and [expedite] is used on a Review Activity:

```powershell
function Invoke-AfterApproved
{
    if ($matches[0] -eq "[expedite]")
    {
        #define classes
        $sysWorkItemContainsActivity = get-scsmrelationshipclass -name "System.WorkItemContainsActivity$"

        #get the parent work item of the incoming Review Activity
        $parentWorkItem = Get-SCSMWorkItemParent -WorkItemGUID $workItem.Get_Id().Guid

        #get all of the Activities from the parent work item, and sort by their Sequence ID
        $activities = Get-SCSMRelationshipObject -bysource $parentWorkItem -Filter "relationshipid -eq '$($sysWorkItemContainsActivity.Id)'" | %{Get-SCSMObject -id $_.targetobject.id} | sort-object sequenceid 

        #find the Review Activity ($workitem) in the Sequence, then add one to get the next Activity in the sequence, and then raise its Priority
        $activities[($activities.IndexOf($workitem) + 1)] | Set-SCSMObject -Property "Priority" -Value "ActivityPriorityEnum.Immediate$"
    }
}
```