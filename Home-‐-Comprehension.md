
# Sample - Follow the template (copy and then complete)

> Directory (ies): List here the main directories 

> Purpose:Describe here what the source code assigned to your group does, 

> Dependencies with other Groups: G2, etc...


# 12. Group 

## Directory (ies):

- src/main/java/de/storchp/opentracks/osmplugin/

## Purpose: 

The source code assigned to the group is used to select and display different map layers.

- Issue #72 involved adding the capability to change map layers, specifically satellite, normal, terrain, and hybrid. The process involved initially introducing the option in the user interface and subsequently implementing the functionality to switch between these layers.

- The Android application's core Java classes, namely BaseActivity.java, DownloadActivity.java, DownloadMapSelectionActivity.java, MainActivity.java, MapsActivity.java, along with maps.xml and strings.xml, constitute a fundamental framework for tracking outdoor activities such as running and cycling. These meticulously designed classes offer a public API that serves as a gateway for external components to seamlessly interact with the application. Primarily responsible for managing the entire lifecycle of tracking activities, they handle the commencement and conclusion of recording sessions while adeptly overseeing associated tasks. Moreover, these classes facilitate the display of maps with diverse layer views, ensuring a comprehensive and dynamic user experience.

## Classes: 

- MapsActivity.java: `MapsActivity` extends `BaseActivity` and implements `SensorListener`, providing features for handling various map layers, UI options, and settings. It supports dynamic map type changes, asynchronous image downloads for custom layers, and integrates a `CustomImageLayer` class for rendering custom images on the map. The code manages tile caching, map configurations (offline and online), and includes various other UI functionalities for map.

  - maps.xml: The `maps.xml` file is a crucial configuration asset in our Android application's map integration module, orchestrating the presentation and functionality of map view options available to users. This XML file structures menu items, each with unique identifiers (`android:id`) and corresponding titles (`android:title`) such as 'normal', 'hybrid', 'satellite', and 'terrain' maps, allowing seamless selection and display of various map types within the application's interface. Despite the current reliance on static maps due to initial budgetary constraints, this file's architecture strategically positions the application for future transitions to more dynamic map functionalities as development progresses. It serves as a foundation for user-friendly map interactions and potential enhancements, aligning with our application's roadmap while offering adaptability for evolving map integration needs.

> Dependencies with other Groups:  

No dependencies were found.

# 13. Group 
## Directory (ies):
src/main/java/de/storchp/opentracks/osmplugin/

## Purpose: 
The primary purpose of Group 13 is to address the feature request related to the absence of an option to select and display the average speed statistic on the map within the OpenTracks OSM plugin.

The team addressed the absence of average speed display on the map in Issue #69 by implementing a selection option for Average Speed. Subtask #1 added entries to `strings.xml` for kilometer and mile per hour representations. Subtask #2 implemented the `AVERAGE_SPEED_KM_H` StatisticElement, enhancing statistical capabilities. Subtask #3 rectified `PreferencesUtils` to enable accurate display of average speed in miles per hour. Subtask #4 coordinated with Team 16 to add an MI/H string for imperial system users. Subtask #5 implemented separate functions for displaying speed in both systems. Subtask #6 ensured accuracy by running tests, validating the correct display of average speed in both kilometers and miles per hour. These enhancements collectively improve the user experience and inclusivity of average speed statistics in the OpenTracks OSM plugin.

## Dependencies with other Groups: 

Group 13 found dependencies with group 16.

# 14. Group 
## Directory (ies):  
src/main/java/de/storchp/opentracks/osmplugin/dashboardapi

## Purpose: 
The API dashboard furnishes a range of classes and methods designed for seamless interaction with the OpenTracks app's database, specifically centered around tracks, track points, and waypoints. It establishes constants and structures crucial for querying and retrieving data concerning recorded tracks, their points, and additional waypoints. These classes serve both as a plugin and as an API within OpenTracks, facilitating the access and manipulation of recorded GPS data. Its functionality spans retrieving detailed information about tracks and waypoints, performing statistical calculations on track points, and handling waypoints sourced from Geo URIs.

## Dependencies with other Groups: 
Trackpoint segment data (list of segment points) from TrackPoint.java is used in src/main/java/de/storchp/opentracks/osmplugin/MapsActivity.java (**Group 12**), to display the color of the polyline on the map. As part of enhancement [#67](https://github.com/rilling/OSMDashboardConcordia/issues/67), this dependency was discovered and utilized to display the legend as requested in the enhancement request. To display the legend on the map, changes were made to src/main/res/layout/map.xml(Not assigned to any group)

# 15. Group 
## Directory (ies):
1. src/main/java/de/storchp/opentracks/osmplugin/  2. src/main/res/values/strings.xml

## Purpose: 
Primary Task: For the given source code that presents a track travelled by the user, divide the track using pins at user desired interval from the starting point.

The main issue is divided into 6 subtask implementations. 
1. Show distance marker on Map in the Settings Option. This added an additional feature in Configure statistics
2. Specify at what interval the distance marker should be displayed. This displays a text box that allows the user to enter an integer value as the distance desired by the user between 2 pins.  
3. Adding functionalities to make markers appear on the track at the interval selected by the user.
4. Create blue pins that pop on the map when user enables pin display.
5. Change the visibility of distance method in MapUtils from private to public to use it in other modules. Assigned to group 16
6. Modify the pin design by displaying the distance between the start point and the location of the pin in the blue circle.

## Dependencies with other Groups: 
Subtask 5 finds dependencies with group 16.


# 16. Group 

## Directory (ies):

- src/main/java/de/storchp/opentracks/osmplugin/utils

## Purpose: 

Collectively, these classes form a comprehensive framework for managing, displaying, and interacting with mapped routes or tracks. They handle preferences, track statistics, file operations, UI elements, and various settings related to mapping and tracking.

FileItem - Represents individual items that can be selected, presumably related to files or themes.
PreferencesUtils - Manages the application's preferences using Android's SharedPreferences. Handles a variety of settings, including map preferences, track smoothing, rendering, statistics units, etc. 
TrackColorMode - Enumerates different track color modes (e.g., by track, by speed).
TrackPointsDebug - Collects debugging information about track points, such as received, invalid, drawn, and paused points.
TrackStatistics - Represents statistical information about a track or a set of tracks. Aggregates data like start time, stop time, total distance, total time, and more.
MapItemAdapter - Handles the selection state of items using a Set<Uri>. Provides a mechanism for selecting and deselecting map items in the UI.
MapMode - Enumerates different map modes (NORTH, DIRECTION, COMPASS).
MapUtils - Provides a set of useful functions for handling geographical data and map-related calculations.

## Dependencies with other Groups:  

No dependencies were found.