I use mongo-3.0.4 on top of XFS. Mmaps fuck up I/O on 3M+ matches, so i recommend to use WiredTrigger. My config:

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




