# Software

> **NOTE:** These are not necessarily set in stone or anything, but are the presumed software libraries we might make use of for particular jobs.

* [Cap'n Proto](https://github.com/capnproto/capnproto) - An RPC framework that is really fast. Exactly what we need for inter-node communication in PolyFS.
* [Sled](https://github.com/spacejam/sled) - High performance local KeyValue store that will back all of our persisted data.
* [raft-rs](https://github.com/pingcap/raft-rs) - Raft implementation in Rust.
* [RoaringTreemap](https://docs.rs/roaring/0.5.2/roaring/treemap/struct.RoaringTreemap.html) - Bitmap that can be used for tracking inode availability in the filesystem.
* [xxHash](https://github.com/Cyan4973/xxHash), [Rust implementation of xxHash](https://github.com/shepmaster/twox-hash), or [rust-fnv](https://github.com/servo/rust-fnv) - Fast hashing function that could be used to hash the keys for the storage index.

# References

* [TiDB Blog](https://pingcap.com/blog/#Engineering) - Lots good references for general architecture of distributed systems in this blog.
* The Raft Paper: [In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf) - The foundational consensus algorithm for building the distributed system.
* [SeaweedFS](https://github.com/chrislusf/seaweedfs) - An up-and-coming fast filesystem and object store that could have some guiding points. Also our greatest competitor at this point, next to Portworx and MooseFS. 😉

# Notes

General thoughts or guidelines:

* Data should be randomly distributed across nodes where possible to prevent data access hotspots.