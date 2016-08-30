# Feature-Rich Java Collections Backed by Accumulo

## Overview
Accumulo Collections is a lightweight library by [Isentropy](http://isentropy.com) that dramatically simplifies development of fast NoSQL applications by encapsulating many powerful, distributed features of [Accumulo](https://accumulo.apache.org) in the familiar Java Collections interface. Accumulo is a giant sorted map with rich server-side functionality, and our [AccumuloSortedMap](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/AccumuloSortedMap.java) is a robust java [SortedMap](https://docs.oracle.com/javase/7/docs/api/java/util/SortedMap.html) implementation that is backed by an Accumulo table. It handles serialization and foreign keys, and provides extensive server-side features like entry timeout, aggregates, filtering, efficient one-to-many mapping, partitioning and sampling. You can [define your own distributed transformations, aggregates, etc](https://github.com/isentropy/accumulo-collections/wiki#user-defined-derived-maps) by implementing Accumulo [iterators](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_iterators) that operate on deserialized java Objects.

## Table of Contents
* [Building](https://github.com/isentropy/accumulo-collections/wiki#building)
* [Installing](https://github.com/isentropy/accumulo-collections/wiki#installing)
* [Overview](https://github.com/isentropy/accumulo-collections/wiki#installing)
 * [Getting Started](https://github.com/isentropy/accumulo-collections/wiki#getting-started)
 * [Constructing Maps](https://github.com/isentropy/accumulo-collections/wiki#instantiating-accumulosortedmap)
 * [Derived Maps Abstract Iterators](https://github.com/isentropy/accumulo-collections/wiki#derived-maps-abstract-accumulo-iterators), and run distributed and on-the-fly on tablet servers.
  * Built-in Derived Maps
    * subMap
    * sample
    * rowStats
    * timeFilter
  * Built-in Map Aggregates
    * valueStats
    * checksum
    * size
  * [User-Defined Derived Maps](https://github.com/isentropy/accumulo-collections/wiki#user-defined-derived-maps)
 * [Bulk Import and Saving Derived Maps](https://github.com/isentropy/accumulo-collections/wiki#bulk-import-putall-and-importall-and-saving-derived-maps) 
 * [Foreign Keys](https://github.com/isentropy/accumulo-collections/wiki#foreign-keys)
 * [Many-to-One Mapping](https://github.com/isentropy/accumulo-collections/wiki#many-to-one-mapping)
 * [Notes on SerDes and serialization](https://github.com/isentropy/accumulo-collections/wiki#serdes-and-serialization)
* [Feature demo and code samples](https://github.com/isentropy/accumulo-collections/wiki#usage)

When used with a properly configured Accumulo and backing [HDFS](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsUserGuide.html), the collections are distributed, fault tolerant, concurrently accessible, fast and enormously scalable. 

Preliminary benchmark tests on MiniAccumulo and MockAccumulo suggest that the Accumulo Collections layer adds very little overhead. See [Benchmarks](Benchmarks).

See [Changelog](Changelog) for version info and email bug reports and feature requests to jwolff@isentropy.com.

## Building
`git clone https://github.com/isentropy/accumulo-collections.git`

`cd accumulo-collections`

`mvn clean package`

The compiled jar is located in target/accumulo-collections*.jar.

## Installing
You can test Accumulo Collections locally using [MockAccumulo](https://accumulo.apache.org/1.4/user_manual/Development_Clients.html#a-idmockaccumuloa-mock-accumulo) (simplest) or [MiniAccumulo](https://accumulo.apache.org/1.4/user_manual/Development_Clients.html#a-idminiaccumuloclustera-mini-accumulo-cluster).

Required in order to use many server-side features : In order to benefit from the server-side aggregates, you must install the jar
where the [tablet server](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_tablet_server) classloaders can find it. You can install the jar in each tablet server's library directory, or you can configure the [VFS](https://blogs.apache.org/accumulo/entry/the_accumulo_classloader) library feature in HDFS and share the jar there (easier IMO). The jar contains [iterators](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_iterators) and [SerDes](https://cwiki.apache.org/confluence/display/Hive/SerDe) needed to compute the server-side aggregates.

## Overview
### Getting Started
AccumuloSortedMap works as you would expect a java [SortedMap] (https://docs.oracle.com/javase/7/docs/api/java/util/SortedMap.html) to work, but first **see the important notes about [SerDes and Serialization](https://github.com/isentropy/accumulo-collections/wiki#serdes-and-serialization) below.** Also, note that the get() command returns a deserialized value object represented by the bytes in Accumulo (ie a **copy**). If you modify a value object, changes will not be saved in the map until you put() it. This is in contrast to common java maps which return the in-memory value object uncopied.

### Instantiating AccumuloSortedMap
There are 2 ways to construct an AccumuloSortedMap: manual construction or factory construction (cleaner). First, create an Accumulo Connector. To test with MockAccumulo use:

     Connector conn = new MockInstance().getConnector("root", new PasswordToken());


#### Manual Construction (for testing)
With manual construction, you specify the Accumulo table that will be used to store the map, and configure your [SerDes](https://github.com/isentropy/accumulo-collections/wiki#serdes-and-serialization) in java code.

    AccumuloSortedMap<Long,Long> llmap = new AccumuloSortedMap<Long,Long>(conn,"map_table_name");
    llmap.setKeySerde(new LongBinarySerde()).setValueSerde(new LongBinarySerde());

Manual construction is discouraged because of naming and serialization conflicts. **It is included for testing purposes**. Factory construction is cleaner, and requires no extra setup in java code.

#### Factory Construction (preferred method)
Constructing AccumuloSortedMap with a [factory](https://github.com/isentropy/accumulo-collections/wiki/AccumuloSortedMapFactory) is the preferred method. **AccumuloSortedMapFactory manages the namespace and table metadata like SerDes**.

    AccumuloSortedMap<Long,Long> llmap = new AccumuloSortedMapFactory(conn,"factory_table").makeMap("map_table_name_in_factory_namespace");

### Derived Maps Abstract Accumulo Iterators
One of the most powerful features of AccumuloSortedMap is the ability to quickly derive transformed maps.
**Derived maps are maps that are created from an original by changing the map's range and/or programmatically iterating over the entries on the [tablet servers](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_tablet_server)**. Derived maps include the submaps of [SortedMap](https://docs.oracle.com/javase/7/docs/api/java/util/SortedMap.html) (eg subMap(), headMap(), tailMap()), the sampling method sample(), and the user-defined deriveMap([DerivedMapper](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/DerivedMapper.java)). Derived maps are implemented by stacking scan [iterators](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_iterators) (server-side) and modifying the scanner's range. Derived maps don't actually touch the root map data, they modify what you see from the root map data. Consequently **derived maps functions are fast and can be chained**. For example, if you want a to sample half of a map's entries from 100 to 200, you can call `map.subMap(100,200).sample(.5)`.  Derived maps always implement [AccumuloSortedMapBase](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/AccumuloSortedMapBase.java), and attempts to write to a derived map will throw an UnsupportedOperationException (ie they are **read-only**). You can however, save the derived map as a new base map with putAll().

### Built-in Derived Maps and Aggregates

#### Sampling and Partitioning Features
AccumuloSortedMap can return a derived map that is a sample view of the original. It works by translating the sample fractional range into a range of hashes, and looking for values of hash(sample_seed+key_bytes) within that range. If you don't supply a sample_seed, the sample will use a random one and the sample() derived map will be random. When you supply a sample_seed, you define an ordering of the keys, and the same fractional hash range within that ordering will produce the **same sample derived map** each sample() call, provided the underlying map doesn't change. In this way you can easily "freeze" samples from a large map. To preserve sample sets when elements are added to a map, you can pass a max_timestamp to sample() that will ignore entries added after a specified time. Sampling occurs on the tablet servers using SamplingFilter.

    AccumuloSortedMap<Long,Long> llmap = new AccumuloSortedMap<Long,Long>(conn,"map_table_name");
    // sample 50% of submap and print key values
    submap.sample(.5).dump(System.out);
    // this should be a DIFFERENT set because the seed is random in both calls to sample()
    submap.sample(.5).dump(System.out);
    long freezeTs = System.System.currentTimeMillis();
    // sample 40% of submap entries based on the ordering of seed "samplingseed", ignore entries after freezeTs
    submap.sample(0,.4,"samplingseed",0,freezeTs).dump(System.out);
    // should always be the SAME map as above (except for modified/deleted entries within sample)
    // because seed and hash range are the same. Ignores entries modified after freezeTs.
    submap.sample(0,.4,"samplingseed",0,freezeTs).dump(System.out);
    // same as submap.sample(0,.4,"samplingseed").timeFilter(0,freezeTs). see below

#### Timestamp-based Submap

    asm.timeFilter(fromTimeMs,toTimeMs)		
  

#### User-Defined Derived Maps
It is easy to define you own derived maps by implementing [DerivedMapper](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/DerivedMapper.java), which stacks a new iterator with options. You should consider extending [DeserializedFilter](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/iterators/DeserializedFilter.java) or [DeserializedTransformingIterator](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/iterators/DeserializedTransformingIterator.java), which handle serialization and allow you to operate directly on the map objects. Some examples of user-defined derived maps are in the separate [Experimental](Experimental) package, including (probably **insecure**) [transformations and filters in Javascript](https://github.com/isentropy/accumulo-collections/blob/master/experimental/src/main/java/com/isentropy/accumulo/experimental/mappers/JavaScriptMappers.java). As an example of user-defined JavaScript-derived maps, consider:

    asm.subMap(100, 200).deriveMap(jsFilter("k % 2 == 0")).sample(.5).deriveMap(jsTransform("v*5"))

which generates a map whose keys are a 50% sample of even keys from 100 to 200, and whose values are 5 times the original values. "k" and "v" bind to the deserialized key and value objects in [ScriptFilter](https://github.com/isentropy/accumulo-collections/blob/master/experimental/src/main/java/com/isentropy/accumulo/experimental/iterators/ScriptFilter.java) and [ScriptTransformingIterator](https://github.com/isentropy/accumulo-collections/blob/master/experimental/src/main/java/com/isentropy/accumulo/experimental/iterators/ScriptTransformingIterator.java). More info about [server-side Javascript filters and transforms here](https://github.com/isentropy/accumulo-collections/wiki/Experimental#server-side-javascript-transforms-and-filters-probably-insecure).


### Bulk Import: putAll() and importAll(), and saving derived maps
The putAll and importAll methods in [AccumuloSortedMap](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/AccumuloSortedMap.java) **batch writes** to Accumulo, unlike put(). You can save a derived map using putAll:

    AccumuloSortedMap savedSubmap = new AccumuloSortedMap(conn,"submap_table_name");
    //you can change serialization here: savedSubmap.setKeySerde(newKeySerde).setValueSerde(newValueSerde);
    savedSubmap.putAll(originalMap.subMap(100,200));

You can also transform the keys and values (ie **reindex**) when saving a new map from an old by implementing a [KeyValueTransformer](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/transform/KeyValueTransformer.java). For example, this KeyValueTransformer will invert the keys and values in the new map:

    AccumuloSortedMap invertedMap = new AccumuloSortedMap(conn,"inverted_table_name");
    invertedMap.putAll(originalMap,new KeyValueTransformer(){
        public Entry transformKeyValue(Object fk, Object fv) {
            // invert key and value
	    return new AbstractMap.SimpleEntry(fv,fk);
	}});

[importAll()](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/AccumuloSortedMap.java#L466) is like putAll, but take an Iterator<Entry> as an argument. This can be used to import entries from other sources, like [input streams and files](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/util/TsvInputStreamIterator.java).

Aside from batching, putAll() and importAll() do not do anything special on the tablet servers. The import data all passes through the **local** machine to Accumulo. The optional [KeyValueTransformer](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/transform/KeyValueTransformer.java) runs **locally**.

### Foreign Keys
Accumulo Collections supports foreign keys with no strict checking. The [ForeignKey](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/ForeignKey.java) object points to a key in another table by wrapping (**String** : target table [factory name](https://github.com/isentropy/accumulo-collections/wiki/AccumuloSortedMapFactory), **String** : table name within factory, **Object** : key in table).
Here's an example of ForeignKey usage:
 
    AccumuloSortedMapFactory fact = new AccumuloSortedMapFactory(conn,"factory_table_table");
    AccumuloSortedMap m1 = fact.makeMap("m1");
    AccumuloSortedMap<String,ForeignKey> m2 = fact.makeMap("m2");	
    m1.put("key1", "value1");
    ForeignKey fk_to_key1 = m1.makeForeignKey("key1");
    m2.put("key2", fk_to_key1);
    // both print "value1"
    System.out.println(fk_to_key1.resolve(conn));
    System.out.println(m2.get("key2").resolve(conn));

### Many-to-One Mapping
Accumulo allows one [row+column](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_data_model) to map to multiple values, and the [Versioning Iterator](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_versioning_iterators_and_timestamps) controls how many values are displayed. The setMultiMap(int max_values) method configures the [Versioning Iterator](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_versioning_iterators_and_timestamps) and enables multiple values to be stored for each key in something like a history. If you have multiMap enabled, you can see the history for each key using:

    // get an Iterator over all values of key 
    Iterator<V> getAll(Object key)
    // get Iterator over all key/value entries, including multiple values
    Iterator<Entry<K,V>> multiEntryIterator()

You can also compute aggregates for each key, similar to SQL statements like 'SELECT SUM(value) ... GROUP BY key'. **The aggregates run on-the-fly as Iterators on the tablet servers.** The following example shows how to computer the mean and max value for each key. 

    AccumuloSortedMap<Number,Number> mm = new AccumuloSortedMap(c,Util.randomHexString(10));
    //unlimited value history for each key
    mm.setMultiMap(-1);
    mm.put(1, 2);
    mm.put(1, 3);
    mm.put(1, 4);
    mm.put(2, 22);
    StatisticalSummary row1= mm.rowStats().get(1);
    //get key 1's stats
    assertTrue(row1.getMean()==3.0);
    assertTrue(row1.getMax()==4.0);
    // size should reflect # keys
    assertTrue(mm.size()==2);
    // count multiple values
    assertTrue(mm.sizeAsLong(true) == 4);
    //sum all values, looking at 1 value per key.  4 +22
    assertTrue(mm.valueStats().getSum() == 26);
    //sum all values, looking at multiple values per key. 2+3+4+22
    assertTrue(mm.valueStats(true).getSum() == 31);

### SerDes and Serialization
 **In order to use sorted map features (eg submap, firstKey) you must ensure that the byte serialization of your keys has the same sort order as your keys**. Regular map features (eg get, put, delete) and [derived maps](https://github.com/isentropy/accumulo-collections/wiki#derived-maps) that ignore key order will work with any key serialization. Accumulo uses [BytesWritable](https://hadoop.apache.org/docs/r2.6.1/api/org/apache/hadoop/io/BytesWritable.html) internally to compare byte representations of keys using unsigned byte-by-byte comparison, and as far as I know there is no way to set an alternate comparitor. The following key Objects can be used with sorted map features out of the box:
* Strings using Utf8Serde (best) or JavaSerializationSerde
* positive [Numbers](https://docs.oracle.com/javase/7/docs/api/java/lang/Number.html) using DoubleBinarySerde, LongBinarySerde, or JavaSerializationSerde

If you want to use another Object type as key in a sorted map, you should implement a SerDe for your key Objects that has the property a.compareTo(b) == new BytesWritable(serde.serialize(a)).compareTo(new BytesWritable(serde.serialize(b)) for all keys a and b.

You can use any SerDe you like for the map's values. The server-side iterators are passed the classname of the SerDe when computing aggregates and derived maps. Customs SerDes must be available to the tablet server classloaders in order to process aggregates.

[JavaSerializationSerde](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/collections/io/JavaSerializationSerde.java) is the default SerDe for key and value in AccumuloSortedMap(). 

See [AccumuloSortedMapFactory](https://github.com/isentropy/accumulo-collections/wiki/AccumuloSortedMapFactory), which is useful for generating maps with preconfigured SerDes. 


## Map-wide Aggregates
Map-wide aggregates are computed using [Accumulo Iterators] (https://accumulo.apache.org/1.7/accumulo_user_manual.html#_iterators) in parallel on the tablet servers. The iterators compute an aggregate object on each tablet server, and AccumuloSortedMap aggregates the tablet aggregates locally. It's analogous [MapReduce](https://en.wikipedia.org/wiki/MapReduce) with # mappers = # tablet servers, and # reducers = 1. Aggregates are implemented using derived maps of [AggregateIterator](https://github.com/isentropy/accumulo-collections/blob/master/src/main/java/com/isentropy/accumulo/iterators/AggregateIterator.java).
 
    //numerical stats work for values that are instances of Number
    MapAggregates.valueStats(submap).getMean();
    //size() is also computed on tablet servers
    submap.size();
    // returns a long containing int checksums of key and value objects. computed on tablet servers
    long checksum = submap.checksum();

## Timeout features
Timeout can be set only on the primary AccumuloSortedMap, not on derived maps. Timeout occurs on the tablet servers and uses [AgeOffFilter] (https://accumulo.apache.org/1.7/accumulo_user_manual#_setting_iterators_via_the_shell) internally for major and minor compaction, ie **timed out entries are deleted from Accumulo**.

    //each key has a last modification timestamp from Accumulo:
    long insertTimestamp = asm.getTimestamp(100);
    asm.setTimeOutMs(5000);
    Thread.sleep(3000);
    asm.put(123, 345);
    Thread.sleep(2000);
    //all entries except 123 will have timed out by now. size should be 1
    System.out.println("map size after sleep = "+asm.size());

## Performance Benchmarks
See [Benchmarks](Benchmarks). 



## Code samples:

Here's a demo some of AccumuloSortedMap's features:
#### Create an AccumuloSortedMap
You create an AccumuloSortedMap by passing a Connector and table name to its constructor, or by calling makeMap() from an [AccumuloSortedMapFactory](https://github.com/isentropy/accumulo-collections/wiki/AccumuloSortedMapFactory). AccumuloSortedMapFactory stores the configuration of maps (serdes, etc) so that they come out preconfigured.

    // Connector c = new ZooKeeperInstance(instanceName,zookeepers).getConnector(myUsername, new    PasswordToken(myPassword));
    // or use mock instance for testing
    Connector c = new MockInstance().getConnector("root", new PasswordToken());
    AccumuloSortedMap asm = new AccumuloSortedMap(c,"mytable");
    asm.setKeySerde(new LongBinarySerde()).setValueSerde(new LongBinarySerde());



#### Map features
    //load some map entries
    for(long i=0;i<1000;i++){
      asm.put(i, 2*i);
    }
    //=200
    asm.get(100);
    // gets insert timestamp from Accumulo
    long insertTimestamp = asm.getTimestamp(100);
    // if you set the map to read-only, put operations will throw an UnsupportedOperationException
    asm.setReadOnly(true);

#### SortedMap features
    AccumuloSortedMapBase submap = asm.subMap(10, 20);
    //=null
    submap(10,20).get(100)
    //=11
    submap(10,20).submap(11,20).firstKey()
		
  
