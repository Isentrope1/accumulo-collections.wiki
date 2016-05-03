## AccumuloSortedMapFactory

[AccumuloSortedMapFactory](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/factory/AccumuloSortedMapFactory.java) is useful for creating [AccumuloSortedMaps](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/AccumuloSortedMap.java) consistently with the same configuration (serdes, etc). AccumuloSortedMap is backed by an AccumuloSortedMap of String->Properties that persists global and table-specific map configurations. The specific properties override the global properties. You instantiate a AccumuloSortedMapFactory by passing a Connector and tableName which will store configs.

Consider setting up a map manually:

    Connector c = new MockInstance().getConnector("root", new PasswordToken());
    AccumuloSortedMap asm = new AccumuloSortedMap(c,"mytable");
    asm.setKeySerde(new LongBinarySerde()).setValueSerde(new LongBinarySerde());

If someone else writes data to the same table with a different serde, the data will be in mixed format and difficult to read. To standardize the serdes of the map backed by "mytable", you can use an AccumuloSortedMapFactory:

    // "factory_table" will hold map-specific metadata
    AccumuloSortedMapFactory fact = new AccumuloSortedMapFactory(c,"factory_table");
    //properties are persisted in accumulo table "factory_table"
    fact.addMapSpecificProperty("mytable", AccumuloSortedMapFactory.MAP_PROPERTY_KEY_SERDE, LongBinarySerde.class.getName());
    fact.addMapSpecificProperty("mytable", AccumuloSortedMapFactory.MAP_PROPERTY_VALUE_SERDE, LongBinarySerde.class.getName());
    AccumuloSortedMap asm = fact.makeMap("mytable");

    
Since the map property data is stored in Accumulo, you don't need to configure to factory each time. Subsequent calls can just invoke:

    AccumuloSortedMapFactory fact = new AccumuloSortedMapFactory(c,"factory_table");
    AccumuloSortedMap asm = fact.makeMap("mytable");


### Map Properties
Currently AccumuloSortedMapFactory supports the following properties, defined in [AccumuloSortedMapFactory](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/factory/AccumuloSortedMapFactory.java) class:

* MAP_PROPERTY_KEY_SERDE : created map's key serde classname
* MAP_PROPERTY_VALUE_SERDE : create map's value serde classname


### AccumuloSortedMapFactory Internals
The AccumuloSortedMapFactory always uses Utf8Serde for key (String) serialization and JavaSerializationSerde for value (Properties) serialization.