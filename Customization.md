## Configuration
For global configuration, `middleware/custom/confs/global-conf.json` is in the following format:
```
{
    "rules": {
        Entity: [
            [Annotator Module Name 1, Annotator Module Name 2],
            [Annotator Module Name 3]
        ]
    },
    "server_ip": IP address of the broker
}
```
For configuration of each node, `middleware/custom/confs/conf-{Node ID}.json` is in the following format:
```
    "annotator_presets": [
        [Annotator Module Name, Complexity, Sensor Name],
        [Annotator Module Name, Complexity, Sensor Name]
    ],
    "sensor_presets": [
        [Sensor Name, Source, "long,lat"]
    ] 
```
Notes:
* Both `global_conf.json` and `conf-{Current Node ID}.json` should be set before the current node runs and cannot be modified at run-time.
* `global_conf.json` should remain the same for all nodes.
* `Module Name` is the name of the custom file under the corresponding folder of `middleware/custom/`, excluding the file extension suffix, such as for annotator module "yolo" corresponding to the file "yolo.py".
* `Complexity` should be an integer from 0 to 100.
* `Sensor Name` is also the name of a sensor file under `middleware/custom/sensors/`.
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

## Annotators
This should be set before the middleware runs and cannot be modified at run-time. Annotator modules must be put under `middleware/custom/annotators/` as `module_name.py`. In the module files, a function named `main()` must be declared and it will be the entry point for the annotator. `main()` should return the result of the annotation. An important note is that the returned value is required to be a python dictionary. The key in the dictionary should correspond to the variables or entities in the conditions of the coming queries. The value to a key will be used to make a decision. Users may declare other helper functions in the same file.

## Sensors
This should be set before the middleware runs and cannot be modified at run-time. This module should help managing the available sensors in the current node. They need to be put under `middleware/custom/sensors/` as `sensor_name.py`. In these module files, a class named `Constructor` is required. This class will be used to start the sensors so as to be ready for the middleware’s use. An abstract class as the template for `Constructor` of sensors is provided as follows:
```
class SensorConstructor:
    def __init__(self, node_id, src):
        self.node_id = node_id
        self.src = src
        self.is_streaming = False
    def stream(self, custom_args):
        self.is_streaming = True
        # Your own asynchronous streaming method
        # (need to pass in a publisher to stream)
        pass
    def get_data(self, custom_args):
        # Get a single frame of latest data
        pass
    def adapt(self, custom_args):
        # Optional: Adapting to network change
        pass
```
The user’s custom `Constructor` class can inherit this class and the user may also add in any helper class or function as needed. A side note is for the optional function `adapt()`, this function will be called when the commander side detects network change and sends some custom network adaptation strategy during streaming. An example can also be found in `middleware/custom/sensors/camera.py`.


## Commander
Commander is a module that runs independently. The implementation of sending a static query is universal and implemented in `application/commander-template.py`. However, the implementation of sending a running query requires data streaming from the corresponding sensor modules. This part is left blank in the template file and users need to add it by themselves following the instructions in the template. An example can be found in `application/commander-camera.py`.
