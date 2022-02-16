
# Configuring Kibana Dashboard :

Configuring Kibana dashboard involves 2 steps I,e

* Visualize the Metrics
* Create Kibana Dashboard

Refer https://github.com/ps-sarath/terraform-cloudfoundry-esapm/wiki to setup APM server

***
# 1.Visualize the Metrics:
***

* Click on Visualize option in Kibana
* Click on Create Visualization Button
* Select the required chart like Lens, Area, Goal, Guage etc
* Select the Application/Micro Service from KQL Search box
* Select Split Group from the Buckets section (Right-Hand side Bottom)
* Select “Terms” from the Aggregation Drop-Down
* Select Parameters which ever is required like CPU, Memory etc from the Field Drop-Down list
* Click on “Update” option
* Click on Save option to save this Visualization

***
# 2.Create Kibana Dashboard
***

* Click on Dashboard option
* Click on Create Dashboard Option
* Click on Add option
* Select the Saved Visualizations (Saved during Visualization of Metrics) from the list.
* Required Parameter Graph will be populated
* Select Short URL from Permalink - Share option & share the Link with the concerned team.

