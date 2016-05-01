## Experimental Accumulo Collections Features

The ./experimental package contains features for testing.

### Server-side JavaScript transforms and filters. PROBABLY INSECURE
See [transformations and filters in Javascript](https://github.com/isentropy/accumulo-collections/blob/master/experimental/src/main/java/com/isentropy/accumulo/experimental/mappers/JavaScriptMappers.java) for code that implements javascript based transforming and filter iterators. The sever-side script running iterators iterators do **no security checks** on the script.

As an example of user-defined JavaScript-[derived maps](https://github.com/isentropy/accumulo-collections/wiki#derived-maps), consider:

    asm.subMap(100, 200).sample(.5).deriveMap(jsFilter("k % 2 == 0")).deriveMap(jsTransform("v*5"))

which generates a map whose keys are a 50% sample of even keys from 100 to 200, and whose values are 5 times the original values. "k" and "v" bind to the deserialized key and value objects in [ScriptFilter](https://github.com/isentropy/accumulo-collections/blob/master/experimental/src/main/java/com/isentropy/accumulo/experimental/iterators/ScriptFilter.java) and [ScriptTransformingIterator](https://github.com/isentropy/accumulo-collections/blob/master/experimental/src/main/java/com/isentropy/accumulo/experimental/iterators/ScriptTransformingIterator.java). The Javascript transform can also be applied to java Object values that javascript understands. In the below example, a javascript transform manipulates a java Map: 

    AccumuloSortedMap mapOfLongToMap = new AccumuloSortedMap(c,"mytable2");
    for(long x=0;x<10;x++){
      Map m = new HashMap();
      m.put("twox", 2*x);
      m.put("threex", 3*x);
      mapOfLongToMap.put(x,m);
    }
    // this is a map of [x,6x]
    mapOfLongToMap.deriveMap(jsTransform("k + v['twox'] + v['threex']")).dump(System.out);;