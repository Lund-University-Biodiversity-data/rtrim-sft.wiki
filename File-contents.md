**app.R**<br/>
This is the main file, containing the UI and server functions to create front- and back-end of the app. It sources the files from folder 'lib' and connects to the databases (postgres, rtrim-params, mongo). The county codes and abbreviations and start years of monitoring schemes are stored as dataframes to the global environment. <br/>

ui: <br/>
First, there is html/css code to adjust the display of some elements, like checkboxes. Then the title panel and the tab structure of the UI and the content of each tab are defined. <br/>

server: _(starts around line 500, but this could have changed)_<br/>
Every UI element has an ID, which is used here either to access the input (input$xxx) or define the output (output$xxx).
  * specart() and specartAnalyse() are reactive functions for species selection
  * specrouteAnalyze(), ..., specrouteMiscAnalyze() are reactive functions for applying the spatial filters to the data
  * data() is executing the database queries for species data. The result can be access as data() in consecutive functions.
  * resultout() does the data analysis. It calls RunTRIMmodel().
  * summarizeRt() collects the input parameters of the analysis for documentation for the user and summarizes the result. Output: excel files <br/>

Then the output of various UI elements is defined, mainly checkboxes, but also year sliders and tables. <br/>
Next, there are functions needed for the map selection feature. <br/>
After that, the output for the verbatimTextOutputs at the bottom of the tabs is defined. <br/>
Then everything needed for the download buttons in the app. <br/>
Followed by the function for the plot output (tab 'display results'). <br/>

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
It loads all the libraries needed for running the app and defines paths and database parameters for accessing the postgres and the mongo database. The url of the API for tab 'Parameters' of the app can also be found in this file (species_list_api_url, ..., list_id_amphibian). <br/>
NOTE: You will have to change the variables to your local folder paths (path_project, path_project_templates, path_project_extract) and your local database parameters (postgres_database, ..., mongo_password; and the project_IDs and project_activity_IDs). url_extract is a link to the download folder, it is not relevant when running the app locally (where you have direct access to the folder). 
* **db_functions.R**<br/>
This file contains most of the database query functions, often in two versions, once for postgres and once for mongodb. Among others: <br/>
  * getListsFromAla() to update database rtrim-params with data from the API
  * getBiotopSites(), getIWCData(), ..., getPKTDataMongo() are queries for site data, which is used for filtering the data (filters in tab 'analyze data')
  * getCountData(), getTabMinus1Mongo(), getTabZeroMongo(), getTabCountMongo(), applySpecificCorrections(), mergeTabs() are the steps of retrieving the requested species data from the mongo database (tab 'get data'). The postgres database query equivalent can be found in UsefulFunctions.R (DoQuery()).
  * exportSaveData() to save the query results to csv and/or rdata files
* **SummarizeFunctions.R**<br/>
This file contains the function DoSummarizeResult() for tab 'Summarize results' in the app. It summarizes the latest file (of the filename given by user) in folder path_project_extract.
* **UsefulFunctions.R**<br/>
This file contains various other functions used in the app. Among others: <br/>
  * DoQuery() is the database query function to get species data from different tables of a postgres database. It runs 3 subqueries (-1, 0, count) and then one overarching query merging the results together. Lastly, it saves the result to csv or rdata files depending on the app user's input (tab'get data'). <br/>
  * RunTRIMmodel() the function doing the actual data analysis. It can save the result as rdata file. <br/>
  * tryCatch.W.E() called in RunTRIMmodel() to collect error and warning messages and return them as part of the analysis output.
  * AddNSspecies() to add northern/southern subspecies or groups of the selected species to the dataset to be analysed as well. Based on table species_limit_north_south in the rtrim-params postgres database.
  * Functions for creating the plots (tab 'Display results')
  * findlatestFile() and ExtractRes() called in SummarizeFunctions.R to find the latest file of a specified name in a folder and to extract the result from that file.
  * MakeXlsFile() called in SummarizeFunctions.R to summarize the results (output of runTRIMmodel()) in excel files <br/>
