FAED Management wiki page


###FAED MANAGEMENT

The FAED project has several components. Each of them is crucial to guarantee a good performance of the system.

The tool to manage all the data related with the FAED project is called faed_management. In order to avoid building a monolithic application, we have decided to design a microservice architecture to accomplish the Single Responsibility principle. To do that, each of the services just handles one kind of date, so we developed an application with high cohesion and low coupling, maintaining its module independence so the project maintenance is also much easier.

The implemented services/applications/modules are described in the following sections. All of them are work automatically when the project is deployed and running as shown in the main page.


### FAED Management _(faed_management)_

It contains the main configurations of the whole project. As it is a Django application, all the settings are described and defined in this module.

We have also installed an administration interface, to be used by the project admin, in order to manage all the data related with the project with admin permission, so some instances can be added modified, while users cannot access some kind of data.


### FAED Management Tool _(faed_management_tool)_

Is the main part of the project and it aims to handle all the data related with FAED. In its main page it is shown the city where the FAED System is deployed with all the components related with it:

Hangars: geopoints where a drone is waiting for a mission. They have an influence area, so a drone cannot fly further than that.
Drones: devices that will bring the AEDs to the nearest point when an emergency occurs.
Drop points: conditioned areas to allow the landing of a drone.
Meteorological stations: due to drone flights limitations, it is important to know the weather at every moment. A drone cannot take off if it is raining or the wind speed is higher than 10m/s.

All of the aforementioned data is managed by this module. The user can add, edit and remove any object and any kind of an object's attribute.

Then, using an Arduino we have built a button which generates random coordinates in the city of Lleida and they are sent via a URL to the system in order to emulate that an emergency has been received. When that happens, it is generated a mission.txt file with all the information and commands related with the drone flight.

It is important to emphasize that the drone flights are emulated and the path between the selected hangar and the required drop point is also calculated in this module when an emergency occurs. However, the system is ready to receive real drone telemetry and represent a real flight in the Liquid Galaxy.


### KML Management _(kml_management)_

As we are displaying the information on a Liquid Galaxy, we need to represent the aforementioned actors using the KML notation.

This module is the one who receives the information from the forms given in the faed_management_tool module and builds the required KML structures to represent each kind of data.

Moreover, using this notation we also display in the Liquid Galaxy all the information related with the weather in the city where the system is deployed.


### FAED Drone Publisher _(faed_drone_publisher)_

Last but not least, every drone, by law, needs to have a license number to identify it. To do that, in our project we are adding a Physical Web Beacon to every drone in the system which will be advertising a URL.

When a user scans the beacon and connects to the advertised site, he/she can see all the information related with the drone, which is, mainly:

Drone identifier number.
Flight origin.
Flight destination.
What emergency it is attending.
Battery status.

This module is the one in charge of building the required sites to display the aforementioned information. To do that, it gets the drone identifier and catches all the information related with the drone.
