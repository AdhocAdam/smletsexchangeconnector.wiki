Before we can enable AML on the connector though we have a few things to take care of:

1. Need to sign up for an Azure Machine Learning studio account (https://studio.azureml.net/)  
    a. This will only take a couple minutes
2. Get the data from your DW into your private Azure subscription. We have two ways of achieving this:  
    a. Connect AML directly to your SCSM data warehouse to perform future uploads with the push of a button. This can be configured via the following Microsoft documentation: https://docs.microsoft.com/en-us/azure/machine-learning/studio/use-data-from-an-on-premises-sql-server.  
    b. Run a query against your SCSM DW, export results as a CSV, and then upload the CSV to Azure. This is the option we'll choose in this tutorial as it's a task you can do on your own and rather quickly
3. Copy the (ML project name here) project to your own Azure subscription  
    a. This ML solution is entirely the result of the hard work of Microsoft Principal Software Engineering Manager [Shashi Lanka Venkata](https://www.linkedin.com/in/shashidhar-lanka-25164217/) as he's setup the _entire_ basis of what we'll need to get the SMLets Exchange Connector leveraging our ML results. I've copied his Azure ML Experiments and bundled them, the trained models, and a sample data set into a project I've published on my Azure ML account. You can copy his (the original experiments) which requires a very small change to get working with your to be uploaded CSV (change from a now missing Azure Blob Storage account to a CSV File) or my bundled version which already includes all the linking and sample CSV dataset so you can quickly see this in action for yourself before uploading your own CSV (which when ready, you can mark to simply replace mine) and enabling it on the SMLets Exchange Connector.
4. Train the Models (ML Experiment 1 of 2)
5. Publish the Web Service (ML Experiment 2 of 2)

**Sign up for Azure ML Studio**  
Let's head over to the Azure Machine Learning Studio and register an account. There are two options - free or paid tiers. For the purposes of playing with Azure ML and seeing how our data works, the free tier is an acceptable path forward. However when it comes to a production deployment, the free tier is not something you should be entertaining. Azure ML's Free Tier doesn't offer SLAs, can't connect directly to a SQL DB (e.g. the SCSM DW), and runs only on a single node. Pricing details can be found [here](https://azure.microsoft.com/en-us/pricing/details/machine-learning-studio/).

Additionally, the other big difference between the tiers is how much data you'll be holding AND how long the training takes for Azure to actually compute. When I was originally building and testing this, I chose the free service and my first simulation of 50,000 dummy Work Items (included in the project) took about 20 minutes to train. The second simulation came in around 50 minutes. A close call for sure, as free accounts are limited to maximum 1 hour simulation run time. Given the general sanitization of the sample dataset, a true production deployment should be using the paid Azure Machine Learning tiers.
