## Overview
Accumulo Collections is a library by [Isentropy](http://isentropy.com) that contains implementations of Java Collections backed by an [Accumulo](https://accumulo.apache.org) instance. Accumulo is itself a performant, distributed sorted byte[] map (BigTable implementation), and our AccumuloSortedMap is a robust java [SortedMap](https://docs.oracle.com/javase/7/docs/api/java/util/SortedMap.html) implementation that simplifies Human-Accumulo Interaction by allowing developers to leverage the power and distributed features of Accumulo using the simple, familiar Java Collections interface. AccumuloSortedMap also provides a number of extra features that are not normally seen in java Collections like entry timeout, server-side aggregates, partitioning and sampling. When used with a properly configured Accumulo and backing [HDFS](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsUserGuide.html), the collections are distributed, fault tolerant, concurrently accessible, fast and enormously scalable.

## Building
`git clone https://github.com/isentropy/accumulo-collections.git`

`cd accumulo-collections`

`mvn clean package`

The compiled jar is located in target/accumulo-collections*.jar.

## Installing

Optional but strongly recommended: In order to benefit from the server-side aggregates, you must install the jar
where the [tablet server](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_tablet_server) classloaders can find it. You can install the jar in each tablet server's library directory, or you can configure the [VFS](https://blogs.apache.org/accumulo/entry/the_accumulo_classloader) library feature in HDFS and share the jar there (easier IMO). The jar contains [iterators](https://accumulo.apache.org/1.7/accumulo_user_manual.html#_iterators) and [SerDes](https://cwiki.apache.org/confluence/display/Hive/SerDe) needed to compute the server-side aggregates.

## Getting Started
**First, see the important notes about key serializations below.**


## SerDes and Serialization
AccumuloSortedMap works as you would expect a java [SortedMap] (https://docs.oracle.com/javase/7/docs/api/java/util/SortedMap.html) to work, but **in order to use sorted map features (eg submap, firstKey) you must ensure that the byte serialization of your keys has the same sort order as your keys**. Regular map features (eg get, put, delete) will work with any serialization. Accumulo uses [BytesWritable](https://hadoop.apache.org/docs/r2.6.1/api/org/apache/hadoop/io/BytesWritable.html) internally to compare byte representations of keys using unsigned byte-by-byte comparison, and as far as I know there is no way to set at alternate comparitor. The following key Objects can be used with sorted map features out of the box:
* Strings using Utf8Serde (best) or JavaSerializationSerde
* positive [Numbers](https://docs.oracle.com/javase/7/docs/api/java/lang/Number.html) using DoubleBinarySerde, LongBinarySerde, or JavaSerializationSerde

If you want to use another Object type as key in a sorted map, you should implement a SerDe for your key Objects that has the property a.compareTo(b) == new BytesWritable(serde.serialize(a)).compareTo(new BytesWritable(serde.serialize(b)) for all keys a and b.

You can you any SerDe you like for the map's values. The server-side aggregate functions are passed the classname of the SerDe when computing aggregates that read and process values. Customs SerDes should be available to the tablet server classloaders in order to process aggregates.