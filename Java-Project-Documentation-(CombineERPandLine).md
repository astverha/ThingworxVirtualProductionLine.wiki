# Project Structure
* CombineERPandLine
  * Source Packages
    * application
    * client
    * configuration
    * gui
    * utils
  * Other Sources
    * src/main/resources
    * <default package> (this package contains the XML configuration file)


# Application package
## RunApplication
This class contains the main method.

* `public static void main(String[] args)` - Create ConfigurationAgent and start the ThingworxClient.

# Configuration package
## ConfigurationAgent
The ConfigurationAgent class uses the static ReadXML class to load the configuration needed to connect to Thingworx. This class also creates the ThingworxClient.

**Instance Variables**  
`private String serverName;`  
`private String appKey;`  
`private List<Line> lines;`  
`private List<AssetThing> things;`  
`private ThingworxClient client;`  

**Methods**  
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

**Instance Variables**  
`private static String serverName;`  
`private static String appKey;`  

**Methods**  
* `public static List<Line> read(File filename)` - Uses the Java SAXParser to read the XML file. Creates a List of Lines, where each Line contains a List of Assets.
* `public static String getServerName()` - Exposes the server name found in the configuration XML.
* `public static String getAppKey()` - Exposes the application key found in the configuration XML.

## Line
Instances of this class are created by ReadXML to contain all necessary information for creating AssetThings conforming Thingworx Manufacturing Apps Lines.

**Instance Variables**  
`private final List<Asset> assets`  
`private final List<ThingProperty> properties`  
`private final String name`  
`private final String description`  

**Methods**  
* `public Line(String name, String description)` - Constructor, initializes the List of Assets and List of ThingProperties.
* `public List<Asset> getAssets()` - Exposes the List of Assets.
* `public List<ThingProperties> getProperties()` - Exposes the List of ThingProperties.
* `public String getName()` - Returns the name of the Line.

## Asset
Instances of this class are created by ReadXML to contain all necessary information for creating AssetThings conforming Thingworx Manufacturing Apps Assets.

**Instance Variables**  
`private final List<ThingProperty> properties;`  
`private final String name;`  
`private final String description;`  
`private String relatedLine;`  

**Methods**  
* `public Asset(String name, String description, String relatedLine)` - Constructor, used by ReadXML to create Assets.
* `public List<ThingProperty> getProperties()` - Exposes the List of ThingProperties.
* `public String getName()` - Exposes the name of the Asset.
* `public String getRelatedLine()` - Returns the name of the Line of which this Asset is a part of.

## ThingProperty
Instances of this class are created by ReadXML to locally track the properties of an Asset.

**Instance Variables**  
`private final String name;`  
`private String value;`  

**Methods**  
* `public ThingProperty(String propertyName, String value)` - Constructor.
* `public String getName()`
* `public String getValue()`
* `public void setValue()`

## StatusEnum
This enum represents the status of an asset in Thingworx Manufacturing Apps (0 to 5).

`NOT_CONFIGURED`  
`WARNING`  
`RUNNING`  
`PLANNED_DOWNTIME`  
`UNPLANNED_DOWNTIME`  
`UNAVAILABLE`  

## TypeEnum
This enum represents the type of an AssetThing (0 or 1).

`LINE`  
`ASSET`  

# Gui package
## GUIAgent
This class is the GUI equivalent of the ConfigurationAgent. Keeps GUI seperate from application.

**Instance Variables**  
`private final ConfigurationAgent agent;`  
`private AssetThing selectedAsset;`  
`private Line selectedLine;`  
`private List<AssetThing> assets;`  

**Methods**  
* `public GUIAgent(ConfigurationAgent agent)` - Constructor.
* `public List<AssetThing> getAllThings`
* `public void setSelectedAsset(AssetThing asset)` - Sets the selected Asset, the asset that is currently being viewed in the GUI.
* `public AssetThing getSelectedAsset()` - Sets the selected Asset.
* `public AssetThing getAssetThingByName(String name)`
* `public void setProductionRate(int rate)` - Updates the production rate of the selected asset.
* `public void breakMachine()` - Puts the selected asset in UNPLANNED DOWNTIME.
* `public void performMaintenance()` - Puts the selected asset in PLANNED DOWNTIME.
* `public void restartMachine()` - Puts the selected asset in RUNNING.
* `public void togglePause()` - Pauses/unpauses thread execution.
* `public List<Line> getLines()`
* `public void setSelectedLine(String name)` - Sets the selected Line.
* `public List<AssetThing> getAssetThingsFromLine()` - Gets all AssetThings related to the selected Line.

## VirtualProductLine
This class extends the javax.swing.JFrame class and contains all logic for the GUI, using the GUIAgent. This class was for the most part generated automatically.