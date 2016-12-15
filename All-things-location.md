###Address correction, geolocation, zip proximity, and campaign radius targeting
User locations are geocoded and stored in `core_location`. Accuracy of core_location lat/long varies depending on quality and precision of the information used to geocode.

Campaign radius targeting in mailings uses (as far as I can tell) core_location. It is possible for users to have a core_location entry but have some part of their address be blank, so be sure to include checks for address elements (like zip) in mailings that use campaign radius targeting and that include user address information via snippet or merge query.

###Radius targeting
Is there any limit to the number of zipcodes that can be entered into the radius targeting function in the mailtool? Is there a way to get the zipcodes for a given set of radii?

You can get all the zips within the radii from us to use in a mergefile using the zip_proximity view--this takes about 9 sec, fine for a one-time download:

> select distinct nearby from zip_proximity where zip in (35801, 90210) and distance < 10;

