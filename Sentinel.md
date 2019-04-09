* Title:	How to build a fault-tolerant redis cluster with sentinel | Sean McGary
  * Url:	https://seanmcgary.com/posts/how-to-build-a-fault-tolerant-redis-cluster-with-sentinel/

* Title:	Redis Sentinel — High Availability: Everything you need to know from DEV to PROD: Complete Guide
  * Url:	https://medium.com/@amila922/redis-sentinel-high-availability-everything-you-need-to-know-from-dev-to-prod-complete-guide-deb198e70ea6

* Title:	NGINX-Demos/redis-demo at master · nginxinc/NGINX-Demos
  * Url:	https://github.com/nginxinc/NGINX-Demos/tree/master/redis-demo

### Redis and Sentinel config options

#### redis.conf
http://download.redis.io/redis-stable/redis.conf

#### sentinel.conf
http://download.redis.io/redis-stable/sentinel.conf

***

The following is a simple network where there are 3 nodes, each running a Redis instance, and a Sentinel instance:
In this system the original state was that **Redis 3 was the master**, while _Redis 1 and 2 were slaves_. A partition occurred isolating the old master. Sentinels 1 and 2 started a failover promoting Sentinel 1 as the new master.

The Sentinel properties guarantee that **Sentinel 1 and 2 now have the new configuration for the master**. However **Sentinel 3 has still the old configuration** since it lives in a different partition.

![](https://i.imgur.com/MOMbRKa.png)

### Pub/Sub Messages
* Title:	Redis Sentinel Documentation – Redis
  * Url:	https://redis.io/topics/sentinel

To get all the messages simply subscribe using PSUBSCRIBE *.
Note: where instance details is specified it means that the following arguments are provided to identify the target instance:

```
<instance-type> <name> <ip> <port> @ <master-name> <master-ip> <master-port>
```

### Removing the old master or unreachable slaves
In order to do this, you need to send a `SENTINEL RESET mastername` command to **all the Sentinels**: they'll refresh the list of slaves within the **next 10 seconds**, only adding the ones listed as correctly replicating from the current master INFO output.

### Removing a Sentinel
Removing a Sentinel is a bit more complex: **Sentinels never forget already seen Sentinels, even if they are not reachable for a long time**, since we don't want to **dynamically change the majority** needed to authorize a failover and the creation of a new configuration number. So in order to remove a Sentinel the following steps should be performed in absence of network partitions:

1. **Stop the Sentinel process** of the Sentinel you want to remove.
1. Send a `SENTINEL RESET *` command to all the other Sentinel instances (instead of * you can use the exact master name if you want to reset just a single master). One after the other, **waiting at least 30 seconds** between instances.
1. Check that **all the Sentinels agree about the number of Sentinels currently active**, by inspecting the output of `SENTINEL MASTER` **mastername** of every Sentinel.

### Adding or removing Sentinels
Adding a new Sentinel to your deployment is a **simple process** because of the **auto-discover mechanism** implemented by Sentinel. All you need to do is to start the new Sentinel configured to monitor the currently active master. **Within 10 seconds** the Sentinel will acquire the **list of other Sentinels** and the **set of slaves attached to the master**.

***

The following is an example of SENTINEL SET command in order to modify the down-after-milliseconds configuration of a master called objects-cache:

```
$ SENTINEL SET objects-cache-master down-after-milliseconds 1000
```

`SENTINEL SET` can be used to **set all the configuration parameters that are settable in the startup** configuration file. Moreover it is possible to change just the master quorum configuration without removing and re-adding the master with `SENTINEL REMOVE` followed by `SENTINEL MONITOR`, but simply using:

```
$ SENTINEL SET objects-cache-master quorum 5
```

### Reconfiguring Sentinel at Runtime
Note that **if you have multiple sentinels** you **should apply the changes to all to your instances for Redis Sentinel to work properly**. This means that **changing the configuration of a single Sentinel does not automatically propagates** the changes to the other Sentinels in the network.

The following is a list of SENTINEL sub commands used in order to update the configuration of a Sentinel instance.

* **SENTINEL MONITOR <name> <ip> <port> <quorum>** This command tells the Sentinel to start monitoring a new master with the specified name, ip, port, and quorum. It is **identical** to the `sentinel monitor` configuration directive in `sentinel.conf` configuration file, with the difference that you can't use an hostname in as ip, but **you need to provide an IPv4 or IPv6 address**.
* **SENTINEL REMOVE <name>** is used in order to remove the specified master: the master will no longer be monitored, and will totally be removed from the internal state of the Sentinel, so it will **no longer listed by SENTINEL masters** and so forth.
* **SENTINEL SET <name> <option> <value>** The SET command is **very similar** to the `CONFIG SET` command of Redis, and is used in order to change configuration parameters of a specific master. Multiple option / value pairs can be specified (or none at all). All the configuration parameters that can be configured via `sentinel.conf` are also configurable using the SET command.

### Sentinel commands
The following is a list of accepted commands, not covering commands used in order to modify the Sentinel configuration, which are covered later.

* **PING** This command simply returns PONG.
* **SENTINEL masters** Show a list of monitored masters and their state.
* **SENTINEL master <master name>** Show the state and info of the specified master.
* **SENTINEL slaves <master name>** Show a list of slaves for this master, and their state.
* **SENTINEL sentinels <master name>** Show a list of sentinel instances for this master, and their state.
* **SENTINEL get-master-addr-by-name <master name>** Return the ip and port number of the master with that name. If a failover is in progress or terminated successfully for this master it returns the address and port of the promoted slave.
* **SENTINEL reset <pattern>** This command will reset all the masters with matching name. The pattern argument is a glob-style pattern. The reset process clears any previous state in a master (including a failover in progress), and removes every slave and sentinel already discovered and associated with the master.
* **SENTINEL failover <master name>** **Force a failover as if the master was not reachable**, and without asking for agreement to other Sentinels (however a new version of the configuration will be published so that the other Sentinels will **update their configurations**).
* **SENTINEL ckquorum <master name>** Check if the current Sentinel configuration is able to reach the quorum needed to failover a master, and the majority needed to authorize the failover. This command should be used in monitoring systems to check if a Sentinel deployment is ok.
* **SENTINEL flushconfig** Force Sentinel to **rewrite its configuration on disk**, including the current Sentinel state. Normally Sentinel rewrites the configuration every time something changes in its state (in the context of the subset of the state which is **persisted on disk across restart**). However sometimes it is possible that the configuration file is lost because of operation errors, disk failures, package upgrade scripts or configuration managers. In those cases a way to to force Sentinel to rewrite the configuration file is handy. This command works even if the previous configuration file is completely missing.

### Sentinel API
By default Sentinel runs using TCP port **26379** (note that **6379** is the normal Redis port). Sentinels accept commands using the **Redis protocol**, so you can use `redis-cli` or any other unmodified Redis client in order to talk with Sentinel.

**using Pub/Sub**, it is **possible to receive push style notifications from Sentinels**, every time some event happens, like a **failover**, or an **instance entering an error condition**, and so forth.

### Testing the failover
At this point our toy Sentinel deployment is ready to be tested. We can just kill our master and check if the configuration changes. To do so we can just do:

```
$ redis-cli -p 6379 DEBUG sleep 30
```

in case you want to run a set of Sentinel instances using Docker with forwarded ports (or any other NAT setup where ports are remapped), you can use the following two Sentinel configuration directives in order to force Sentinel to announce a specific set of IP and port:

```
sentinel announce-ip <ip>
sentinel announce-port <port>
```

Note that Docker has the ability to run in **host networking mode** (check the --net=host option for more information). This should create no issues since ports are not remapped in this setup.

***

All the configuration parameters can be modified at runtime using the `SENTINEL SET` command.

***

1. **down-after-milliseconds** is the time in milliseconds an instance should not be reachable (either does not reply to our PINGs or it is replying with an error) for a Sentinel starting to think it is down.
1. **parallel-syncs** sets the **number of slaves that can be reconfigured to use the new master after a failover at the same time**. The lower the number, the **more time it will take for the failover process to complete**, however if the slaves are configured to serve old data, you may not want all the slaves to re-synchronize with the master at the same time. While the replication process is mostly non blocking for a slave, there is a moment when it stops to load the bulk data from the master. **You may want to make sure only one slave at a time is not reachable by setting this option to the value of 1**.

***

The **quorum** is the number of Sentinels that **need to agree about** the fact the master is not reachable, in order for **really mark the slave as failing**, and eventually start a fail over procedure if possible.

**Quorum**: the minimum number of members required for a group to officially conduct business and to cast binding votes, often but not necessarily a majority or supermajority

So for example if you have **5 Sentinel processes**, and the quorum for a given master set to the value of 2, this is what happens:

* If two Sentinels agree at the same time about the master being unreachable, one of the two will try to start a failover.
* If there are at **least a total of three Sentinels reachable**, the failover will be authorized and will actually start.

In practical terms this means **during failures Sentinel never starts a failover if the majority of Sentinel processes are unable to talk** (aka no failover in the minority partition).

***
### Configuring Sentinel
The Redis source distribution contains a file called `sentinel.conf` that is a self-documented example configuration file you can use to configure Sentinel, however a typical minimal configuration file looks like the following:

You **only need to specify the masters to monitor**, giving to each separated master (that may have any number of slaves) a different name. There is **no need to specify slaves**, which are **auto-discovered**. Sentinel will update the configuration automatically with additional information about slaves (in order to retain the information in case of restart). The configuration is also rewritten every time a slave is promoted to master during a failover and every time a **new Sentinel is discovered**.

```
sentinel monitor mymaster 127.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 60000
sentinel failover-timeout mymaster 180000
sentinel parallel-syncs mymaster 1

sentinel monitor resque 192.168.1.3 6380 4
sentinel down-after-milliseconds resque 10000
sentinel failover-timeout resque 180000
sentinel parallel-syncs resque 5
```

The example configuration above, **basically monitor two sets of Redis instances**, each composed of a master and an undefined number of slaves. One set of instances is called `mymaster`, and the other `resque`.

The meaning of the arguments of sentinel monitor statements is the following:

```
sentinel monitor <master-group-name> <ip> <port> <quorum>
```

### Fundamental things to know about Sentinel before deploying
1. You need **at least three Sentinel instances** for a robust deployment.
1. The three Sentinel instances should be placed into computers or virtual machines **that are believed to fail in an independent way**. So for example different physical servers or Virtual Machines executed on **different availability zones**.
1. Sentinel + Redis distributed system does not guarantee that acknowledged writes are retained during failures, since Redis uses asynchronous replication. However there are ways to deploy Sentinel that make the window to lose writes limited to certain moments, while there are other less secure ways to deploy it.
1. You **need Sentinel support in your clients**. Popular client libraries have Sentinel support, but not all.
1. There is no HA setup which is safe if you don't test from time to time in development environments, or even better if you can, in production environments, if they work. You may have a misconfiguration that will become apparent only when it's too late (at 3am when your master stops working).
1. Sentinel, Docker, or other forms of **Network Address Translation or Port Mapping** should be mixed with care: Docker performs **port remapping**, **breaking Sentinel auto discovery of other Sentinel processes** and the list of slaves for a master. Check the section about **Sentinel and Docker** later in this document for more information.


### Running Sentinel
If you are using the redis-sentinel executable (or if you have a symbolic link with that name to the redis-server executable) you can run Sentinel with the following command line:

```
$ redis-sentinel /path/to/sentinel.conf
```

Otherwise you can use directly the redis-server executable starting it in Sentinel mode:

```
$ redis-server /path/to/sentinel.conf --sentinel
```

Both ways work the same.

However **it is mandatory to use a configuration file when running Sentinel**, as this file will be used by the system in order to save the current state that **will be reloaded in case of restarts**. Sentinel will simply **refuse to start if no configuration file is given** or if the configuration file path is not writable.

Sentinels by **default** run listening for connections to **TCP port 26379**, so for Sentinels to work, **port 26379 of your servers must be open to receive connections** from the IP addresses of the other Sentinel instances. Otherwise Sentinels **can't talk and can't agree** about what to do, so failover will never be performed.

This is the full list of Sentinel capabilities at a macroscopical level (i.e. the big picture):

* **Monitoring**. Sentinel constantly checks if your master and slave instances are working as expected.
* **Notification**. Sentinel can notify the system administrator, another computer programs, via an API, that something is wrong with one of the monitored Redis instances.
* **Automatic failover**. If a master is not working as expected, Sentinel can start a failover process where a **slave is promoted to master**, the other additional slaves are reconfigured to use the new master, and the applications using the Redis server informed about the new address to use when connecting.
* **Configuration provider**. Sentinel acts as a source of authority for clients service discovery: clients connect to Sentinels in order to ask for the address of the current Redis master responsible for a given service. **If a failover occurs, Sentinels will report the new address**.

Redis Sentinel provides **high availability for Redis**. In practical terms this means that using Sentinel you can create a Redis deployment that resists without human intervention to certain kind of failures.

**Sentinel: to watch over as a guard**

* Title:	Redis Sentinel Documentation – Redis
  * Url:	https://redis.io/topics/sentinel
