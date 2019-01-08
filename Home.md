* Title:	Using Redis as an LRU cache – Redis
  * Url:	https://redis.io/topics/lru-cache

**LRU** means Least Recently Used  
**LFU** means Least Frequently Used  

**LFU** Redis will try to track the **frequency of access of items**, so that the ones used rarely are evicted while the one used often have an higher chance of remaining in memory.

If you think at **LRU**, an item that was **recently accessed but is actually almost never requested**, will not get expired, so the risk is to evict a key that has an higher chance to be requested in the future. LFU does not have this problem, and in general should adapt better to different access patterns.

For example we have single slot for cache, and there are two pages for caching candidate, `/users` and `/cars`, and following applies

```
/users: last accessed 10 minutes ago, 20 total access
/cars: last accessed 10 seconds ago, 2 total access
```

which one would you prefer? 
If you use LRU (Least Recently Used), it will cache `/cars`,   
if you use LFU (Least Frequently Used) it will cache `/users`.

***

* Title:	persistence - What do the acronyms AOF and RDB stand for in Redis? - Stack Overflow
  * Url:	https://stackoverflow.com/questions/45040666/what-do-the-acronyms-aof-and-rdb-stand-for-in-redis

> **AOF** stands for **Append Only File**. It's the change-log style persistent format.  
> **RDB** is for **Redis Database File**. It's the **snapshot** style persistence format.

**RDB is for Redis Database Backup file**.
RDB file is a dump of all user data stored in an internal, compressed serialization format at a particular timestamp which is used for **point-in-time recovery** (recovery from a timestamp).

**AOF stands for Append Only File**.
AOF is actually a persistence technique in which an RDB file is **generated once and all the data is appended to it** as it comes.

If you care a lot about your data, but still can live with a **few minutes of data loss in case of disasters**, you can simply use RDB alone.



***

The Kubernetes project includes a **Helm chart for Redis** that bootstraps a single-instance deployment with persistence and a network policy. However, a **single containerized Redis instance is a single point of failure**, as well as a **scalability barrier**.

Redis is an open source, in-memory data structure store that is designed to be fast and simple. Built for real-time performance, **most requests to Redis complete in less than a millisecond**, allowing a single server to **handle millions of concurrent requests** per second.

### Promoting a Redis Slave Automatically
* Title:	How To Configure Redis Replication on Ubuntu 16.04 | DigitalOcean
  * Url:	https://www.digitalocean.com/community/tutorials/how-to-configure-redis-replication-on-ubuntu-16-04

Automatically promoting a Redis slave requires coordination with the **application layer**. This means that the implementation depends heavily on the **application environment**, making it **difficult to suggest** specific actions.

However, we can go over the **general steps** needed to accomplish an automatic failover. The steps below assume that all of the Redis servers have been configured to access one another:

* From the application, **detect that the master server is no longer available**.
* On one slave, execute the `slaveof no one` command. This will **stop replication** and **promote it to master** status.
* Adjust any settings on the **new master to align with the previous master settings**. This can be done in advance in the configuration file for most options.
* **Direct traffic from your application to the newly promoted Redis master**.
* On any **remaining slaves**, run `slaveof new_master_ip new_master_port`. This will make the slaves stop replicating from the old master, discard their (now deprecated) data completely, and **start replicating from the new master**.

***

Title:	Redis Sentinel Documentation – Redis
Url:	https://redis.io/topics/sentinel