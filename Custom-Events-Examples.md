The Custom Events script (smletsExchangeConnector_customEvents.ps1) is an optional addon to the SMLets Exchange Connector that allows you further customize the connector _without_ having to manage your changes through updates. Custom Events is a script comprised of several functions that when Custom Events are enabled, allows the connector to call said functions as mail processing occurs such as:

https://github.com/AdhocAdam/smletsexchangeconnector/blob/69908ca68258002758dca5cdbe107d1c6aedce0f/smletsExchangeConnector_customEvents.ps1#L31-L266

## **Invoke-AfterTake**

For example, let's say you want to notify the members of a Support Group _after_ someone Takes a Work Item. You can introduce the following PowerShell inside that function. Since the function occurs within the context of the connector's Update-WorkItem function all of the variables are there for use. Examples of further customization could be things like introducing a custom HTML template that is called to maintain consistency with the look of your notifications.

```powershellInvoke-AfterTake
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

        Send-EmailFromWorkflowAccount -toRecipients $scsmEmailObject.TargetAddress -subject "[$($WorkItem.id)] was taken" -body "<b>$($WorkItem.Id)</b> was taken by $($commentLeftBy.DisplayName)" -bodytype "HTML"
    }
}
```