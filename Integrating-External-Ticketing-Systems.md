Whether it be an external ticketing system or another one within your own organization. The SMLets Exchange Connector can be quickly and ever so slightly adjusted to process said systems. As long as their own unique ticket ID exists in the subject an email, all that stands in the way of preventing duplicate Work Items from those systems are

* A class extension for the primary Work Item classes (Incidents, Service Requests, Change Requests, Release Requests, or Problems)
* A new regex match for the external ID

For starters, we need to extend the Incident class with a new string property in its own dedicated management pack. For example, you could create a class extension for Incidents called "ThirdPartyTicketID". For consistency (and ease of reporting), you may want to extend the other primary classes with the identical property name but just be sure to put them in their own respective class extension management packs. In this way, Incidents, Service Requests, Change Requests, and Problems would all have a Class Extension called "ThirdPartyTicketID" giving you the ability to create/update those Work Items based on the external parties needs.

Once you've done this, head into the connector's core processing loop seen [here](https://github.com/AdhocAdam/smletsexchangeconnector/blob/7ff16bf3f3bce64a39396080173d6f9f4d9e3939/smletsExchangeConnector.ps1#L3298-L3320). Here is where we can introduce a new regex match condition for the third party ticket id. For example, let's say the system you are working with generates tickets that look like [CASE#235235234]. You would introduce a new match criteria that looks like the following -

```powershell
"\[[C][A][S][E][#][0-9]+\]" {$result = get-scsmobject -class $irClass -filter "ThirdPartyTicketID -eq '$($matches[0])'"; if ($result){update-workitem $email "ir" $result.name} else{$externalTicket = new-workitem $email $defaultWorkItem $true; Set-SCSMObject -smobject $externalTicket -Property "ThirdPartyTicketID" -value $($matches[0]) }}    
```

Just like the stock SCSM classes, here we're looking against Incidents whose "ThirdPartyTicketID" property equals the incoming CASE#456456 style formatting. If its found, the SCSM Incident's Action Log is updated. If it isn't found, a New Incident is created and it's "ThirdPartyTicketID" property set so that subsequent (or even the same) run of connector can process updates.

But if you're looking to do some sanity checking before pushing to production, you can use the following PowerShell script to locally test your match criteria and ensure that you only return a **single** result.

```powershell
$subject = "this is about [CASE#0738454]"

#define work item prefix regexes
$irRegex = "[I][R]"
$srRegex = "[S][R]"
$prRegex = "[P][R]"
$crRegex = "[C][R]"
$maRegex = "[M][A]"
$raRegex = "[R][A]"

#the core switch within SMEXCO
switch -Regex ($subject)
{
    #SCSM core classes
    "\[$irRegex[0-9]+\]" {write-host "this was an incident" $matches[0]}
    "\[$srRegex[0-9]+\]" {write-host "this was an service request" $matches[0]}
    "\[$prRegex[0-9]+\]" {write-host "this was an problem" $matches[0]}
    "\[$crRegex[0-9]+\]" {write-host "this was an change request" $matches[0]}
    "\[$maRegex[0-9]+\]" {write-host "this was an review activity" $matches[0]}
    "\[$raRegex[0-9]+\]"  {write-host "this was a manual activity" $matches[0]}
    #merge replies test = subject is a Reply but does not contain any of the Work Item prefixes
    "([R][E][:])(?!.*\[(($irRegex)|($srRegex)|($prRegex)|($crRegex)|($maRegex)|($raRegex))[0-9]+\])(.+)" {$matches[0]}
    #Some external ticketing system
    "\[[C][A][S][E][#][0-9]+\]" {write-host "this was a 3rd party ticket ticket" $matches[0]}

    #no matches
    default {write-warning "NO MATCHES"}
}
```

## Building Regular Expressions

If you're not familiar with using regular expressions within PowerShell, they can feel like a completely different language. But when it comes to matching text patterns, they are the goto tool of choice. So how can you quickly build match patterns with minimal regex experience? Let's start with some examples so you can get started fast.

Let's say you watch to match:
- **[IR1354]**

    Square brackets are special character within regular expressions, so we need to ensure the square bracket is taken literally. This can be done with a blackslash 
    ```regex
    \[
    \]
    ```
    We need to match some very specific text. We can use square brackets to look for I and R as opposed to any letter
    ```regex
    [I][R]
    ```
    We need to match any number **[0-9]**, of any length **+**
    ```regex
    [0-9]+
    ```

    Now let's put it all together:
    ```regex
    \[[I][R][0-9]+\]
    ```

- **[RANDOMTEXT1354]**

    Square brackets are special character to regular expressions, so we need to ensure the square bracket is taken literally. This can be done with a blackslash 
    ```regex
    \[
    \]
    ```
    We need to match some unknown amount of letters **[A-Z]**, of any length **+**.
    ```regex
    [A-Z]+
    ```
    We need to match any number **[0-9]**, of any length **+**
    ```regex
    [0-9]+
    ```

    Now let's put it all together:
    ```regex
    \[[A-Z]+[0-9]+\]
    ```

- **CASE#09734985**

    We need to match the word CASE
    ```regex
    [C][A][S][E]
    ```
    We need to match a # sign
    ```regex
    [#]
    ```
    We need to match any number **[0-9]**, of any length **+**
    ```regex
    [0-9]+
    ```

    Now let's put it all together:
    ```regex
    [C][A][S][E][#][0-9]+
    ```

Want to use PowerShell to quickly assemble some skeleton Regex?
```powershell
$var = "CASE#"
$letters = $var.ToCharArray()
$regex = @()
foreach ($letter in $letters)
{
    $regex += "[" + $letter + "]"
}

$regex -join ""
```

Need help creating your own regex? Head over to [regexr.com](https://regexr.com/).

## Understanding Messages Classes 
Message Classes are behind the scenes descriptors for the type of message being sent. Whether it be an email, encrypted email or meeting request. The following are such examples:
- _Emails_: IPM.Note
- _Encrypted Emails_: IPM.Note.SMIME
- _Digitally Signed Emails_: IPM.Note.SMIME.MultipartSigned
- _Meetings_: IPM.Schedule.Meeting.Request
- _Meeting Cancellations_: IPM.Schedule.Meeting.Canceled

You can view Message Classes in Outlook by navigating to "View", then "View Settings", click "Columns", and then on the left side of Available Columns scroll until you find "Message Class". Add this field to the right underneath "Subject" but before "From". When you click OK you'll see that your Outlook view has been updated to show the type or Message Class of the item in your inbox.

![Outlook View Settings](https://user-images.githubusercontent.com/6636040/142298147-9972e399-2045-4241-872e-76d7e55f5dd9.PNG)

![Outlook View Settings](https://user-images.githubusercontent.com/6636040/142298163-f4e52cee-70cd-4803-8f40-cea6d9c92fdd.PNG)

![Outlook View Settings Adding and Removing Columns](https://user-images.githubusercontent.com/6636040/142298165-c82a30bd-2a96-478d-9415-5327ca3e5b54.PNG)

![Outlook Inbox view showing Message Class](https://user-images.githubusercontent.com/6636040/142297893-50e30577-60b8-42b3-9abb-a85f11577ef2.PNG)

Looking for a run down of Message Classes? Check out this [Microsoft doc](https://docs.microsoft.com/en-us/office/vba/outlook/concepts/forms/item-types-and-message-classes)