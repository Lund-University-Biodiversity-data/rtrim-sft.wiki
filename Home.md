Welcome to the rtrim-sft wiki!

This will give you an overview over the structure of this project, where to find what.


Rtrim-sft is a project to develop a shinyapp interface for using rtrim to analyse bird trends from Svensk Fågeltaxering (SFT). It includes fetching data from the SFT server, running rtrim analyses and handle the results (some displaying and producing output-files (.xlsx)).


**To run the app locally, you need to download the following files and folders:**<br/>
app.R<br/>
lib (folder)<br/>
www (folder)<br/>
templates (folder)<br/>

**furthermore required:**<br/>
extract (folder, writing right required)<br/>

access to database<br/>
create additional database rtrim-params using the file rtrim-params.sql<br/>
sudo -u postgres psql < rtrim-params.sql

**the following r packages:**<br/>
library(shiny)<br/>
library(shinythemes)<br/>
library(DBI)<br/>
library(pool)<br/>
library(readxl)<br/>
library(writexl)<br/>
library(shinycssloaders)<br/>
library(rtrim)<br/>
library(jsonlite)<br/>
library(mongolite)<br/>
library(DTedit)<br/>
library(rjson)<br/>
library(stringr)<br/>
library(RCurl)<br/>
library(shinyjs)<br/>
library(leaflet)<br/>
library(sf)<br/>


For updating your rStudio from version 3 to version 4 for this project see file upgrade_from_R_3_to_R_4.md