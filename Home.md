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

#Endpoints

#Dependencies