## Assets

* Asset_C_Producer
* Asset_B_Producer
* Asset_Cutter
* Asset_Folder
* Asset_Polishing

Each asset has its own "Temperature" property and implements the "SimulationThingShape" (see below). Very important is that each asset has subscriptions on DataChanges of:

* **GoodCount** : this means that the asset has produced its product, so in this subscription the input stocks are decreased. In a production line the product(s) are added to the buffer of 'NextAsset' (see below). If the asset is the end of the production line or the only machine in it, the 'finished product' is added to the ERP.
* **pushedStatus** : this subscription listens to the pushedStatus of the asset. Whenever the status of an asset changes this subscription is triggered. Only when the pushedStatus is equal to 4, which means _'Unplanned downtime'_ , a ticket in 4me is created.

![Design of a machine production line](https://github.com/ddvlanck/ThingworxVirtualProductionLine/blob/master/MachineProductionLineDesign/MachineProductionLineDesign.pdf)

## Other Things

* ### 4meThing

This Thing has 2 properties:

1. **API_Token** (Password) : contains api token needed to connect with 4me.
2. **URL** (String) : url of 4me server.

And also 2 services:

1. **Get4meConfigurationItem** : gets the configuration item (CI) for 'connected' to an asset, whose name needs to be send as a parameter of the service.
2. **Create4meRequest** : creates a ticket in 4me.

* ### ERPSimulationDB.DataSource

This Thing has multiple services needed to create, read, update and delete information in the database. These services are mainly used in the mashup for ERP simulation. To check this out, start the 'MachineProductionERPMashup'.


## Thing Shapes

* ### SimulationThingShape

This shape has 6 properties:

1. **BufferQuantity** (int) : amount of products in the buffer of an asset
2. **GoodCount** (int) : how much _good _products were produced
3. **BadCount** (int) : how much _bad _products were produced
4. **pushedStatus** (int) : status of the asset (replaces Thingworx property _status_)
5. **NextAsset** (ThingName) : name of next asset in production line
6. **IdealRunRate** (int) : maximum run rate of producing for an asset

It also has 1 service:

1. **checkIfCanProduce** : this service checks if the asset is able to produce its product. The service checks the buffer of the asset. If the asset needs input besides its own buffer, then the service also checks if there's enough stock of that input. This method is called from the Java program. _Each thing implementing this Thing Shape has to override this method!_
