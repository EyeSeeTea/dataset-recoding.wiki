# Goal
This app serves one purpose, to move datavalues from one dataset params into a different dataset params.
Each dataset entry is made of:
 - Dataset: The type of dataset to fulfill.
 - Period: The time period associated with the datavalues.
 - OrganisationUnit: The organisation unit associated with the datavalues.
 - Attributes: A dynamic set of pairs (category/option) that depends on the type of dataset.

The process goes like this:

 1. Select dataset configuration (dataset, period, organisation, attributes combination)
 2. Load form and datavalues into the page in order to check the current datavalues for that combination (readonly).
 3. Select a new configuration (period, organisation or attributes combination).
 4. Move datavalues from the original dataset configuration into the new selected one, which means deleting the old datavalues and posting the same datavalues into a new dataset config.
 
#Structure

Dataset-recoding is a javascript app made for dhis2 that uses the following technologies:
 - html/css: uses bootstrap3 for the markup
 - angular.js: gives the app a general structure.
 - jquery: required for some DOM interaction
 - endpoints: dhis2 api to retrieve, delete and post data

The file structure of the app goes like this:

```
	├── app.js
	├── core
	│   └── dhis2Api.js
	├── dhis.js
	├── directives
	│   ├── authorization
	│   ├── header
	│   ├── loader
	│   ├── menu
	│   ├── messages
	│   ├── modaldialogbox
	│   ├── progressBar
	│   └── treeorganisationunit
	├── img
	│   ├── nrc_logo.gif
	│   └── nrc_squared_logo.png
	├── include
	│   ├── angular-1.3.7
	│   ├── angular.treeview
	│   ├── bootstrap-3.3.1-dist
	│   └── jquery
	├── index.html
	├── languages
	│   └── en.json
	├── manifest.webapp
	├── modules
	│   └── datasetRecoding
	│       ├── datasetRecodingController.js
	│       └── datasetRecodingView.html
	└── README.md
```

These are the details:

 - manifest.webapp: Is a text file that serves the metadata of the app to the dhis2 server once the app has been installed. Includes app name, logo, and so.

 - index.html: The main file where all the resources (external js, css, libraries) are imported. Some global initialization is done here too.

 - app.js: The angular file where the navigation inside the module is configured, i18N is also prepared here.

 - languages: The folder where there is 1 file per language, every translatable string must be here.

 - include: Libraries included in the app (angular, bootstrap,jquery)
 - img: Resources folder
 - directives: Angular.js directives, useful for reusing html components and dealing with common dhis stuff.
 - modules: The app module, which includes a controller and its view. In the controller the functions attached to the angular scope are the ones invoked from the view and the rest of the functions (declared with **var**) are kept as private to the module.
 - core: One file where all the mini factories declared to consumed the dhis2 api endpoints are declared. 

#Endpoints
In order to deal with the data the app consumes some endpoints:

 - **/api/24/dataSets/**: Required to get de datasets and the organisation units related to those datasets.
 - **/api/24/dataValues.json**: Required to delete the datavalues from the current configuration.
 - **/api/24/categoryCombos/:id.json**: Required to find out the new UID for the category option combination.
 - **/api/24/dataValueSets**: Required to POST new values into the dataset.
#Dependencies