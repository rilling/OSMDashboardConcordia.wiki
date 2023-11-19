
# Sample - Follow the template (copy and then complete)

> Directory (ies): List here the main directories 

> Purpose:Describe here what the source code assigned to your group does, 

> Dependencies with other Groups: G2, etc...


# 12. Group 
> Directory (ies):  

> Purpose:Test

> Dependencies with other Groups:  



# 14. Group 
## Directory (ies):  
src/main/java/de/storchp/opentracks/osmplugin/dashboardapi

## Purpose: 
The API dashboard furnishes a range of classes and methods designed for seamless interaction with the OpenTracks app's database, specifically centered around tracks, track points, and waypoints. It establishes constants and structures crucial for querying and retrieving data concerning recorded tracks, their points, and additional waypoints. These classes serve both as a plugin and as an API within OpenTracks, facilitating the access and manipulation of recorded GPS data. Its functionality spans retrieving detailed information about tracks and waypoints, performing statistical calculations on track points, and handling waypoints sourced from Geo URIs.

## Dependencies with other Groups: 
Trackpoint segment data (list of segment points) from TrackPoint.java is used in src/main/java/de/storchp/opentracks/osmplugin/MapsActivity.java (**Group 12**), to display the color of the polyline on the map. As part of enhancement [#67](https://github.com/rilling/OSMDashboardConcordia/issues/67), this dependency was discovered and utilized to display the legend as requested in the enhancement request. To display the legend on the map, changes were made to src/main/res/layout/map.xml(Not assigned to any group)



