**app.R**<br/>
This is the main file, containing the UI and server functions to create front- and back-end of the app.

**www/**<br/>
These are image files used in the title panel of the app interface.

**templates/**<br/>
This folder contains templates that are provided to the app user for download. <br/>
_misc_data_upload_template.xlsx_ is a template for if the user wants to upload their own data for analysis (if they select 'Miscellaneous system' in the app). <br/>
_species_set_template.xlsx_ is a template for uploading a custom set of species to select for analysis.

**lib/**<br/>
This folder contains files with key variables and functions sourced in app.R. <br/>
* **config_template.R**<br/>
This file is a template for your _config.R_ file, which you have to create.
It loads all the libraries needed for running the app and defines paths and database parameters. You will have to change the variables to your local folder paths and your database parameters.
* **db_functions.R**<br/>
This file contains most of the database query functions, often in two versions, once for postgres and once for mongodb.
* **SummarizeFunctions.R**<br/>
This file contains the function DoSummarizeResult() for tab 'Summarize results' in the app.
* **UsefulFunctions.R**<br/>
This file contains various other functions used in the app. Among others: <br/>
DoQuery() is a database query function to get species data from a postgres database <br/>
MakeXlsFile() called in SummarizeFunctions.R to summarize the results in excel files <br/>
Functions for creating the plots (tab 'Display results')
