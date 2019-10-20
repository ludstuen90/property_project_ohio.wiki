# What is scraped? 

In general, we can assume the following information is stored for each county: 
```
parcel_number
account_number
legal_acres
legal_description
owner
date_sold
date_of_LLC_name_change
date_of_mortgage
mortgage_amount
property_class
property_rating
land_use
tax_district
school_district_name
school_district
tax_lien
tax_lien_information_source
cauv_property
owner_occupancy_indicated
county
tax_address
TaxData
PropertyTransfer


```

Key: <br>
❌ Information not available <br>
⌛️ Information available, scraping process being created 

## Warren County
⌛️  Date of LLC name change (<a href="https://github.com/ludstuen90/property_project_ohio/issues/54">*Enhancement, not MVP*</a>) <br>
❌ Property Class <br>
❌ Property Rating <br>
❌ Rental Occupancy Boolean<br>
⌛️ Property Transfers (*Enhancement, not MVP*) <br>
⌛️ Delinquent Tax Amount (<a href="https://github.com/ludstuen90/property_project_ohio/issues/53">*Enhancement, not MVP*</a>) <br>


## <a href="https://github.com/ludstuen90/property_project_ohio/milestone/3">Cuyahoga County</a>
❌ Account Number: This field is used only to pull in Warren County information; <br>
❌ Mortgage amount (only appears to be stored in PDFs, which aren't easily scraped. Instead, we scrape PropertyTransfers)<br>
❌ CAUV property<br>
❌ Next year's taxes (Pay in 2019, as of December, 2018... in 2019, this would be taxes for pay year 2020)<br>
❌ Date of LLC name change <br>
❌ Rental Occupancy Boolean<br>
⌛️ School District (<a href="https://github.com/ludstuen90/property_project_ohio/issues/104">*Enhancement, not MVP*</a></a>)<br>

## Franklin County
❌ Account Number (Only applicable in Warren County)<br>
❌ Date of LLC Name change <br>
❌ Property Rating <br>
❌ Tax Delinquent/Tax Delinquent Year <br>
⚠️  Property Transfers: Site doesn't explicitly list who guarantor is on site, so we store a blank line -- in keeping with the idea that this system stores what information it can, but leaves blank unknown information.  <br>

## Summit County
⌛️Beginning the process of scraping records

## Montgomery County
<b>Via CSV files</b>: <br>
❌ date sold <br>
⌛️ mortgate date, amount  <br>
❌ property_rating <br>
❌ school_district (Though the school district name is stored correctly, this refers to the number) <br>
❌ owner_occupancy <br>
❌ tax lien <br>

<b>Via mcrealestate.org site</b>: <br>
❌ date_of_LLC_name_change <br>
❌ date_of_mortgage <br>
❌ mortgage_amount  (Another site) <br>
:question: property_class <br>
:question: property_rating <br>
:warning: land_use Available in a non-integer format: `R - SINGLE FAMILY DWELLING, PLATTED LOT` - not capturing <br>
❌ school_district_name <br>
❌ school_district <br>
❌ tax_lien <br>
❌ tax_lien_information_source <br>
:warning: cauv_property - County is still updating this info, as of Oct. 2019<br>
:question:   owner_occupancy_indicated -- potentiall, but not sure<br>


## Hamilton County
❌Recorder data unstructured; will not analyze Hamilton County
Files to scrape hamilton county captured in commit `5452c59fa5ffd4c446019a2e6fe8c1dfde0a8c7d`