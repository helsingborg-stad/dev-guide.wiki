# Upgrade database for Municipio

The core theme has a upgrade functionality to make maintenance on the database. This is to enshure that we use the best possible name standard and not being limited to previous decisions. 

It's recommended to make small update procedures affecting a single change in each. It's possible to make several updates at once. Municipio will loop trough all update function's and execute them chronologically. 

* Find the class Municipio/Upgrade
* Add a new function named v_[NEW_VERSION_NUMBER], 
* Add your upgrade code, return true when update was successful. 

The upgrade functionality will run at first visit of the page. 
