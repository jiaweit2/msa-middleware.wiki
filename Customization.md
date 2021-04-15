## Global Configuration
Format as follows:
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
* `Annotator Module Name` is the name of the annotator file, excluding the file extension suffix, such as "yolo" corresponding to "yolo.py".
* `Complexity` should be an integer from 0 to 100.
* `Sensor Name` is also the module name of a sensor file.

