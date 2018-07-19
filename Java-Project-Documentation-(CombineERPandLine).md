# application package
## RunApplication
This class contains the main method.

* `public static void main(String[] args)` - Create ConfigurationAgent and start the ThingworxClient.

# configuration package
## ConfigurationAgent
The ConfigurationAgent class uses the static ReadXML class to load the configuration needed to connect to Thingworx. This class also creates the ThingworxClient.

* `public ConfigurationAgent(String filename)` - Reads from XML configuration file and creates a List of AssetThings and sets configuration parameters (serverName and appKey).
* `public ClientConfigurator getConfiguration()` - Provides the ClientConfiguration (URI, AppKey, SSLErrors) for the configuration of the ThingworxClient.
* `public void classToThingConversion()` - Method used in the constructor of this class. ReadXML reads the XML file and creates instances of Asset and Line, this method converts these instances to instances of the AssetThing class (see further).
* `public void togglePause()` - Toggles the pause boolean of the ThingworxClient. Pauses/unpauses thread execution.
* `public ThingworxClient getClient()` - Exposes the created ThingworxClient.
* `public List<AssetThing> getThings()` - Gets all the AssetThings.
* `public AssetThing getThingByName(String name)` - Gets an AssetThing by name.
* `public List<Line> getLines()` - Gets all the Lines.
* `public Line getLineByName(String name)` - Gets a Line by name.

## ReadXML
This class reads the provided XML file. The file has to conform to the guidelines proposed in the example in the documentation folder.

* `public static List<Line> read(File filename)` - Uses the Java SAXParser to read the XML file. Creates a List of Lines, where each Line contains a List of Assets.
* `public static String getServerName()` - Exposes the server name found in the configuration XML.
* `public static String getAppKey()` - Exposes the application key found in the configuration XML.

## Line
Instances of this class are created by ReadXML to contain all necessary information for creating AssetThings.

**Instance Variables**
`private final List<Asset> assets  
private final List<ThingProperty> properties  
private final String name  
private final String description`

* `public Line(String name, String description)` - Constructor, initializes the List of Assets and List of ThingProperties.
* `public List<Asset> getAssets()` - Exposes the List of Assets.
* `public List<ThingProperties> getProperties()` - Exposes the List of ThingProperties.
* `public String getName()` - Returns the name of the Line.