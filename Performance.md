I use mongo-3.0.4 on top of XFS. Mmaps will fuck up your I/O on 3M+ matches, so i recommend to use wiredTrigger. Recommended FS for mongo is XFS or at least ext4. Workers use Redis very active , mostly for semaphores, queues and stats.

Small reference point for performance issues. My instance (it's actually just my desktop) has i3-2120 CPU, 24GB RAM and ultimately slow storage (raidz1 of WD Reds with zvol/XFS). It can handle ~1.2k API request per minute with 70 workers. Workers are bounded with: Network > CPU > RAM > IO.

Redis and mongo load on 1.2k RPM:

    instantaneous_ops_per_sec:1494

 .

    insert query update delete getmore command % dirty % used flushes vsize  res qr|qw ar|aw netIn netOut conn     time
       116   197    105     17       0   268|0     4.3   72.1       0  3.8G 3.6G   0|0   1|0  297k   104k   62 01:22:30
       113   196    102     12       0   262|0     4.7   72.1       0  3.8G 3.6G   0|0   1|0  301k   110k   62 01:22:31
       128   166     78      9       0   232|0     5.0   72.2       0  3.8G 3.6G   0|0   1|0  353k   100k   62 01:22:32
       123   200    114      5       0   254|0     5.3   72.2       0  3.8G 3.6G   0|0   1|0  345k   112k   62 01:22:33
       100   204    117      3       0   248|0     5.5   72.2       0  3.8G 3.6G   0|0   1|0  274k   109k   62 01:22:34


    

My MongoDB config:

    storage:
        engine: "wiredTiger"
        dbPath: "/var/lib/mongodb"
        directoryPerDB: true
        journal:
            enabled: false
        wiredTiger:
            collectionConfig:
                blockCompressor: zlib
            engineConfig:
                cacheSizeGB: 5
    systemLog:
        destination: file
        path: "/var/log/mongodb/mongod.log"
        logAppend: true
    processManagement:
        fork: false
    net:
        bindIp: 127.0.0.1
        port: 27017
        wireObjectCheck : false
        unixDomainSocket: 
            enabled : true
    operationProfiling:
        slowOpThresholdMs: 1000




