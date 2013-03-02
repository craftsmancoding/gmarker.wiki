= About Gmarker =

Gmarker is an integration of the https://developers.google.com/maps/[Google Maps API (v3)] for MODX Revolution which lets you easily display maps with markers on your site.  It perform geocoding on address information and cache the results.

== Components ==

 * https://github.com/craftsmancoding/gmarker/wiki/Gmarker-Snippet[Gmarker Snippet]
 * https://github.com/craftsmancoding/gmarker/wiki/Gmap-Snippet[Gmap Snippet]
 * https://github.com/craftsmancoding/gmarker/wiki/Glocation-Snippet[Glocation Snippet]

== Getting Started ==
See the page dedicated to https://github.com/craftsmancoding/gmarker/wiki/Getting-Started[Getting Started].

For more information on the relevant Google APIs see 

 * https://developers.google.com/maps/documentation/
 * https://developers.google.com/maps/documentation/geocoding/

== Features ==

=== GeoCoding Addresses ===

If your MODX pages contain location information (i.e. address, city, state, zip), then you can use the Gmaps MODX Extra to lookup the latitude and longitude of that location and store it inside Template Variables (i.e. custom fields) on each page.  The Gmaps Extra implements the Google Maps Api (https://developers.google.com/maps/documentation/geocoding/) to geocode address information into latitude/longitude information.

=== Easily Draw Maps ===

The Gmaps Extra includes the https://github.com/craftsmancoding/gmarker/wiki/Gmap-Snippet[Gmap Snippet], a powerful Snippet that includes many options for displaying exactly the map you want.

=== Map Markers ===

The https://github.com/craftsmancoding/gmarker/wiki/Gmarker-Snippet[Gmarker Snippet] can also be used to drop markers onto your map.  This is useful if your site contains many location records (e.g. pages for multiple stores), and you want an easy way to display them all.