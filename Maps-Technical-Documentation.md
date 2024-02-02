**Overview**
The Maps page is responsible for displaying an interactive map using the Google Maps API. Users can search for locations, view routes between selected locations, and visualize their current location.

**Components**
* MapView: Utilizes the react-native-maps library to display an interactive map.
* Marker: Represents a point of interest on the map, such as the user's current location, origin, or destination.
* GooglePlacesAutocomplete: Provides a search bar for users to input location queries, powered by the Google Places Autocomplete API.
* MapViewDirections: Renders a polyline between two locations to display a route on the map.

**State Variables**
* origin: Stores the coordinates of the selected origin location.
* destination: Stores the coordinates of the selected destination location.
* showDirections: Controls the visibility of the route directions on the map.
* distance: Stores the calculated distance in miles between the origin and destination locations.

**Functions**
* moveTo: Animates the map to a specified position.
* traceRoute: Initiates the route tracing process by fetching directions between the origin and destination locations and calculating the distance.
* onPlaceSelected: Updates the origin or destination based on the selected location from the autocomplete search results.
* calculateDistance: Computes the distance in miles between two sets of latitude and longitude coordinates using the Haversine formula.

**Constants**
* GOOGLE_API_KEY: API key used to authenticate requests to the Google Maps API.

**Dependencies**
* react-native-maps: Provides components for displaying maps and markers.
* react-native-google-places-autocomplete: Enables the implementation of a search bar with autocomplete functionality for location queries.
* react-native-maps-directions: Allows rendering route directions on the map between two locations.

**Styling**
* container: Styles the outer container of the Maps page.
* map: Sets the dimensions of the map to fit the entire screen.
* searchContainer: Styles the container for the search bar and trace route button.
* input: Styles the input fields for the origin and destination addresses.
* button: Styles the trace route button.
* buttonText: Styles the text of the trace route button.
* distanceText: Styles the text displaying the calculated distance between the origin and destination.