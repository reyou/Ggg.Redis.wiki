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