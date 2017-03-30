```json
{
    "apps" : [
       {
            "name" : "AkkaPlay-WebChat",
            "globalDefinition": "Akka is a toolkit and runtime for building highly concurrent, distributed, and resilient message-driven applications on the JVM",
            "commands" : "./target/universal/play-java-1.0-SNAPSHOT/bin/play-java "
        }
        {
            "name" : "NodeJS",
            "globalDefinition": "Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient.",
            "specificDefinition": "This application runs in a single thread",
            "commands" : "node app.js"
        },
        {
            "name" : "NodeJSCluster",
            "globalDefinition": "Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient.",
            "specificDefinition": "A single instance of Node.js runs in a single thread. To take advantage of multi-core systems, this application use Node’s cluster library.",
            "commands" : "node master.js"
        }

    ],
    "chats": [
        {
            "numChats": 1,
            "users": [10, 20, 30, 40, 50, 60]
        },
        {
            "numChats": 2,
            "users": [20, 25, 30, 35]
        },
        {
            "numChats": 4,
            "users": [10, 12, 15, 17]
        }
    ]
}
```
