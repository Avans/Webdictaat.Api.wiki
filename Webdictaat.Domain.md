# Domain

The domain project contains entity framework objects.
These objects form the interface that can be used to access the database.

The domain uses the '[model first](https://www.tutorialspoint.com/entity_framework/entity_model_first_approach.htm)' approach of the [entity framework](https://docs.microsoft.com/en-us/ef/). 

## Updating the domain

The domain models are accessable via the WebdictaatContext in the data folder of the Webdictaat.Api project.
This folder also contains the migrations that are used to deploy the database.

1. Change the model
2. Run 'Add-Migration <<name>>' in the package manager console
3. Run 'Update-database' command in the package manager console.
