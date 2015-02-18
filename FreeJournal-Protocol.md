**This is the first (rough work in progress) draft of the FreeMessage 1.0 document publishing protocol.**

AUTHORS: Phil, Wenxue, Fernando

# Abstract Goals

# Overall System Architecture

## Documents and Collections

## Node Communications

# Message Protocol

## Message Types

The FreeJournal protocol is designed to be extensible in allowing any number of message types to be passed to the inter-node communications channels.  Each message is JSON formatted and stripped of nonessential whitespace before being base64 encoded for the BitMessage network.  All messages share a common structure, with the following universal JSON elements:

```
FJ_message = {
    "protocol" : "FJ1.0", 
    "type_id" : [message type ID, see below],
    "original_sender" : [sender BitMessage address],
    "signature" : [full FJ_message payload signature by "original_sender" public key],
    "time_created" : [original message creation time, UTC, no reliability guarantees]
    ...
}
```

where the remainder of the fields are specified by the individual message.  All binary data, including signatures, is base64-encoded.

FreeJournal messages are signed for authentication, so that only publishers can create associated collection and document messages.  However, any node can rebroadcast these messages unmodified with the same signature.  This is intended to keep popular messages alive in the BitMessage network despite the message expiry of 2-28 days inherent in the BitMessage system (see: BitMessage TTL).

### Collection Index Message (PubCollection)

```
PubCollection = {
    ...
    "type_id" : 1,
    "title" : [collection title],
    "description" : [collection description],
    "keywords" : [collection keywords],
    "address" : [collection channel BitMessage address (see above)],
    "documents" : [comma-separated list of SHA256 document hashes],
    "merkle" : [Merkle root of 'documents' list above],
    "BTC" : [Bitcoin address associated with publisher],
    "version" : [index revision number]
}
```

Each message can be identified by its "merkle" field, which is assumed to be unique.

Each message captures the state of a collection of documents, encapsulating the available documents and metadata around their publication.

When a node *subscribes* to a collection, its default behavior will be to rebroadcast the associated PubCollection message every two weeks or any time it sees a request (see below), for a total maximum of one rebroadcast per week.

### Document Share Message (PubDocument)

```
PubDocument = {
    ...
    "type_id" : 2,
    "title" : [document title],
    "description" : [document description],
    "part" : [sequential part number, for document chunking into smaller sizes],
    "payload" : [binary document payload, base64 encoded],
    "hash" : [SHA-256 hash of document (for integrity check)],
    "merkle" : [path of document to Merkle root through Merkle tree],
    "BTC" : [Bitcoin address associated with publisher]
}
```

Each message can be uniquely identified by its "hash" field, which is assumed to be unique.

Each message captures the transmission of a single part of a single document (up to 180 kB).

PubDocument messages are rebroadcast by any node subscribing to the document collection if the last time the node has seen the message broadcast on the network exceeds two weeks or a document request is encountered.

### Rebroadcast Request (Rebroadcast)

```
Rebroadcast = {
    ...
    "type_id" : 3,
    "resource_type_id" : [type of message to rebroadcast],
    "resource_id" : [unique identifier of resource],
    "resource_channel" : [BitMessage address where the resource was originally sent]
}
```

A rebroadcast request need not be uniquely identified (and if necessary can be through the BitMessage message ID).

A rebroadcast request encapsulates a node's request to retrieve any of the other message types if these messages are not found in the BitMessage network (have expired due to time to live).

All listening nodes will rebroadcast the relevant resource to the appropriate channel of the FreeJournal network (the "resource_channel") will rebroadcast if they have not seen the message broadcast in over a week, up to a maximum of once per week.

The "resource_channel" field must match the channel to which the rebroadcast request is sent.

### Private Document Share Message (PrivDocument)

```
PrivDocument = {
    ...
    "type_id" : 4,
    [..., same as PubDocument]
}
```

The document share message is intended to share documents between nodes, with all associated metadata intact.  All nodes subscribing to a collection will download all documents published to that collection, reassembling and caching these documents locally to be rebroadcast on request.

In order to allow for private document collections, the protocol allows for the AES encryption of the payload, description, and title of any document message.  These AES keys can then be shared offline/out-of-band or through BitMessage private message.

# Trusted Timestamping

Trusted timestamping of each individual document is achieved by cross-referencing OP_RETURN data in the Bitcoin blockchain with [todo describe this]