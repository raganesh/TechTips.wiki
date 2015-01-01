Memcache to be used extensively, for all pieces of data that are mostly read-only.

[This article](https://snarfed.org/app-engine-memcache-shared-vs-dedicated) has some good data points comparing Shared vs Dedicated memcache. Apparently not much difference between the two, for low cached data sizes (lower 10s of MBs?)

It is better to store serialized JSON itself in cache, rather than entity objects. Saves on serialization costs. But application design needs to consider the possibility of serving aggregate of multiple cached objects as part of single response.