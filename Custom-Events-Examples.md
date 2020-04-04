The Custom Events script (smletsExchangeConnector_customEvents.ps1) is an optional addon to the SMLets Exchange Connector that allows you further customize the connector _without_ having to manage your changes through connector upgrades. Custom Events is a script comprised of several functions that when Custom Events are enabled, allows the connector to call said functions as mail processing occurs such as:

* Invoke-BeforeProcessAppointment
* Invoke-AfterCreateIR
* Invoke-BeforeUpdateAnyWorkItem
* Invoke-AfterUpdateRA
* Invoke-AfterAcknowledge
* Invoke-AfterRejected
* Invoke-BeforeAttachFiles

And many more!

## **Invoke-AfterTake**

For example, let's say you want to notify the members of a Support Group _after_ someone Takes a Work Item. You can introduce the following PowerShell inside that function. Since the function occurs within the context of the connector's _Update-WorkItem_ function all of the variables are there for use. Examples of further customization could be things like introducing a custom HTML template that is called to maintain consistency with the look of your notifications.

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