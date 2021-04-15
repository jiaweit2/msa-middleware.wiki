## Global Configuration
In the following format:
```
{
    "annotator_presets": {
        Node ID: [Annotator Module Name, Complexity, Sensor Name]
    },
    "sensor_presets": {
        Node ID: [Sensor Name, Source, "long,lat"]
    }, 
    "rules": {
        Entity: [
            [Annotator Module Name 1, Annotator Module Name 2],
            [Annotator Module Name 3]
        ]
    },
    "server_ip": IP address of the broker
}
```
Notes:
* `Module Name` is the name of the corresponding custom file, excluding the file extension suffix, such as for annotator module "yolo" corresponding to the file "yolo.py".
* `Complexity` should be an integer from 0 to 100.
* `Sensor Name` is also the module name of a sensor file.
* `"rules" - entity` means that an entity can be annotated by some combinations of annotators. In the above example, entity can be annotated by `Annotator Module Name 1` and `Annotator Module Name 2` together, or, `Annotator Module Name 3` alone.
* `server_ip` is the ZeroMQ message broker's IP address. One broker is needed. Use `./start.sh -s` to start a server (broker) at a node.


## Query
In the following format:
```
{position=Lat,Long}
{status=running/static}
/Name = Decision({
    "result 1": conditions,
    "result 2": conditions,
    ...
})
```
Notes:
* Position logic is currently not ready.
* There are two different statuses of the query. If the status is `static`, it simply means it is a static query. If the status is `running`, it means the data from the sensors will be streamed to the commander.