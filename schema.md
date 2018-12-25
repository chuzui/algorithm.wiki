## Json

```
{
    "userName": "Martin",
    "favouriteNumber": 1337,
    "interests": ["daydreaming", "hacking"]
}

```

82 bytes
[Schema evolution in Avro, Protocol Buffers and Thrift]

## Protocol Buffers

```
message Person {
    required string user_name        = 1;
    optional int64  favourite_number = 2;
    repeated string interests        = 3;
}
```

33 bytes

## Avro

Avro formatted data can be stored in files, in unstructured stores like HBase or Cassandra, and can be sent through messaging systems like Kafka. [managing schemas]

```
record Person {
    string               userName;
    union { null, long } favouriteNumber;
    array<string>        interests;
}
```

32bytes

## Thrift

```
struct Person {
  1: string       userName,
  2: optional i64 favouriteNumber,
  3: list<string> interests
}
```

59bytes

[managing schemas]: https://www.oreilly.com/ideas/the-problem-of-managing-schemas
[Schema evolution in Avro, Protocol Buffers and Thrift]: http://martin.kleppmann.com/2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html