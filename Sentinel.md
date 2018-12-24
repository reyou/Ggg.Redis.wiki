### Running Sentinel
If you are using the redis-sentinel executable (or if you have a symbolic link with that name to the redis-server executable) you can run Sentinel with the following command line:

```
$ redis-sentinel /path/to/sentinel.conf
```

Otherwise you can use directly the redis-server executable starting it in Sentinel mode:

```
$ redis-server /path/to/sentinel.conf --sentinel
```

This is the full list of Sentinel capabilities at a macroscopical level (i.e. the big picture):

* **Monitoring**. Sentinel constantly checks if your master and slave instances are working as expected.
* **Notification**. Sentinel can notify the system administrator, another computer programs, via an API, that something is wrong with one of the monitored Redis instances.
* **Automatic failover**. If a master is not working as expected, Sentinel can start a failover process where a **slave is promoted to master**, the other additional slaves are reconfigured to use the new master, and the applications using the Redis server informed about the new address to use when connecting.
* **Configuration provider**. Sentinel acts as a source of authority for clients service discovery: clients connect to Sentinels in order to ask for the address of the current Redis master responsible for a given service. **If a failover occurs, Sentinels will report the new address**.

Redis Sentinel provides **high availability for Redis**. In practical terms this means that using Sentinel you can create a Redis deployment that resists without human intervention to certain kind of failures.

**Sentinel: to watch over as a guard**

* Title:	Redis Sentinel Documentation – Redis
  * Url:	https://redis.io/topics/sentinel
