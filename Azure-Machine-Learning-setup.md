To enable the connector leverage Azure Machine Learning, you'll need a Azure ML Studio account and the respective experiments for the connector consume. The following will walk you through this brief setup and how you can test the service outside of the connector to make sure all is working.

1. Need to sign up for an Azure Machine Learning studio account (https://studio.azureml.net/)  
    a. This will only take a couple minutes
2. Get the data from your DW into your private Azure subscription. We have two ways of achieving this:  
    a. Connect AML directly to your SCSM data warehouse to perform future uploads with the push of a button. This can be configured via the following Microsoft documentation: https://docs.microsoft.com/en-us/azure/machine-learning/studio/use-data-from-an-on-premises-sql-server.  
    b. Run a query against your SCSM DW, export results as a CSV, and then upload the CSV to Azure. This is the option we'll choose in this tutorial as it's a task you can do on your own and rather quickly
3. Copy the (ML project name here) project to your own Azure subscription  
    a. This ML solution is entirely the result of the hard work of Microsoft Principal Software Engineering Manager [Shashi Lanka Venkata](https://www.linkedin.com/in/shashidhar-lanka-25164217/) as he's setup the _entire_ basis of what we'll need to get the SMLets Exchange Connector leveraging our ML results. Not to mention, the sample dataset of 50,000 tickets comes from another [Azure Machine Learning Ticket Classification project which is the result of collaboration between Microsoft and Endava](https://github.com/karolzak/support-tickets-classification#3-run-the-example). I've copied both the Azure ML Experiments, Endava's sample data set, and trained models into a project I've published on my Azure ML account. You can copy his (the original experiments) which requires a very small change to get working with your to be uploaded CSV (change from a now missing Azure Blob Storage account to a CSV File) or my bundled version which already includes all the linking so you can quickly see this in action for yourself before uploading your own CSV (which when ready, you can mark to simply replace the included sample one cited above) and enabling it on the SMLets Exchange Connector.
4. Train the Models (ML Experiment 1 of 2)
5. Publish the Web Service (ML Experiment 2 of 2)

**Sign up for Azure ML Studio**  
Let's head over to the Azure Machine Learning Studio and register an account. There are two options - free or paid tiers. For the purposes of playing with Azure ML and seeing how our data works, the free tier is an acceptable path forward. However when it comes to a production deployment, the free tier is not something you should be entertaining. Azure ML's Free Tier doesn't offer SLAs, can't connect directly to a SQL DB (e.g. the SCSM DW), and runs only on a single node. Pricing details can be found [here](https://azure.microsoft.com/en-us/pricing/details/machine-learning-studio/).

The other big difference between the tiers is how much data you'll be holding AND how long the training takes for Azure to actually compute. When I was originally building and testing this, I chose the free service and my first simulation of Endava's 50,000 Work Items (included in the project) took about 20 minutes to train. The second simulation came in around 50 minutes. A close call for sure, as free accounts are limited to maximum 1 hour simulation run time. Given the sanitization of the sample dataset per Microsoft and Endava's project, a true production deployment should be using the paid Azure Machine Learning tiers.

**Get data from SCSM DW by running a SQL query and exporting to CSV**  
Next, lets run the following query against our SCSM DW. This will output Closed Incidents and Service Requests into a common format we can export to CSV.

```sql
SELECT ir.Title as 'Email_Subject',
ir.Description as 'Email_Description',
ir.Classification as 'Case_Subject',
ir.TierQueue as 'Queue_Name',
'ir' as 'Case_CaseType'
FROM IncidentDim as ir
WHERE ir.Source like '%email%'
    and ir.Status like '%Closed%'
AND ir.createddate > '1-1-2019'

UNION ALL

SELECT sr.Title as 'Email_Subject',
sr.Description as 'Email_Description',
sr.Area as 'Case_Subject',
sr.SupportGroup as 'Queue_Name',
'sr' as 'Case_CaseType'
FROM ServiceRequestDim as sr
WHERE sr.Source like '%email%'
    and sr.Status like '%Closed%'
AND sr.createddate > '1-1-2019'
```

As you can see, we really have the same query twice just ever so slightly different to grab Incidents and Service Requests. This also is your opportunity to tailor the date range or anything else you'd like (e.g. maybe you only want this feature to work for a few Support Groups so you limit the Work Item's by their Assigned Support Group) if you want to filter out your older and potentially less accurate data. You'll also notice this query is only looking against Closed Work Items. The rationale here being a Work Item that is in some active status of sorts may potentially still be going through changes which could adversely affect the ML training. However you choose to run the query, save the results out a CSV called "Tickets.csv". 

Next let's run a trimmed down version of the same query to get just the Email data:

```sql
SELECT ir.Title as 'Email_Subject',
ir.Description as 'Email_Description'
FROM IncidentDim as ir
WHERE ir.Source like '%email%'
    and ir.Status like '%Closed%'
AND ir.createddate > '1-1-2019'

UNION ALL

SELECT sr.Title as 'Email_Subject',
sr.Description as 'Email_Description'
FROM ServiceRequestDim as sr
WHERE sr.Source like '%email%'
    and sr.Status like '%Closed%'
AND sr.createddate > '1-1-2019'
```

This should only be showing us the Work Item Title and Description, which is to say the Email Subject and Body since these Work Items were created from Email as per their Source. Let's save these results out as "Emails.csv". Keep your two CSVs at the ready, because we're not ready to upload just yet.

Finally, the one thing you should not do (however tempting it might be) is to change the aliases used for the columns. The ML experiments are using hardcoded column names, so if you change something here in the queries when you attempt to train the model it will fail unless you perform additional modifications within the Experiments. It's doable, but could lead to some initial deployment frustration.

**Copy the (ML Project name here) or the original Experiments to your own Azure subscription**  
As I stated earlier, this entire ML solution is the result of the hard work of Shashi Lanka Venkata and sample data from Microsoft/Endava. But since I've somewhat tailored the project for the needs of the connector, you have two choices to get this deployed into your Azure subscription:

**(Option 1)** You can choose to copy the individual experiments and open them in your own subscription. This provides the most detailed walkthrough and an opportunity to understand how to tune and refine your training models. The only change this will require changing the initial data set used from Shashi Lanka Venkata from Azure Blog Storage to the CSV files you upload from your SCSM DW results.

- Part 1: https://gallery.azure.ai/Experiment/Email-Classification-for-Automated-Support-Ticket-Generation-Step-1-of-2-Train-and-Evaluate-Models-3
- Part 2: https://gallery.azure.ai/Experiment/E-mail-Classification-for-Automated-Support-Ticket-Generation-Step-2-of-2-Create-Web-Service-with-Trained-Models-2
	
**(Option 2)** You can copy the Project I've published which contains both Shashi Lanka Venkata's Experiments, Microsoft/Endava's Sample Ticket Data/Emails, and corresponding Sample Data Models. Copying the Project has the advantage that all of the links, etc. are already setup and ready to go. As such, this is a rather hassle free deployment as all you would need to do is upload your own CSV Datasets and overwrite the Sample Datasets included in the Project. Then you can:
- Run the first experiment
- Overwrite the models with the new models
- Run the second project
- Publish the Web Service
    
As such, copying my project down to your Azure subscription overlooks a lot of the configuration nuances from the Azure Gallery Posts above.
		
		
**Get data from SCSM DW by running a SQL query and exporting to CSV (continued)**  
Now let's upload the CSVs as our new data sets. If you've copied my Project, you'll want to update the Existing Dataset called "Tickets" and "Emails" with the respective CSVs you've saved. If you've copied the original Experiments from Shashi, there isn't anything to overwrite so you can just upload both.

[[https://github.com/AdhocAdam/smletsexchangeconnector/blob/AdhocAdam-MachineLearning/ConfigurationScreenshots/AzureMachineLearning/01.png|alt=createAML]]