# Courses (Work in progress)
```
{
    id: <Object ID>,
    name: "Title",
    description: "describe something here",
    difficulty: <int of how hard it is>,
    shortname: "used for url",
    lessons: [
        {
            name: "Lesson name",
            prompt: "prompt under name",
            code: "code to go in editor",
            categories: [Array of strings describing categories]
        },
        ...
    ]
}
```
# Scenes (WIP)
```
{
    id: <unique id for the scene>,
    name: <name of the scene>,
    owner_id: <id of the owner of the scene>,
    settings: {
        map: {
           skyColor: <string of hex color code>,
           showFloor: <boolean>,
           floorColor: <string of hex color code>,
           showCoordHelper: <boolean on whether to show grid or not>
        },
        camera: {
           positon: <either [x, y, z] or a string "x y z">,
           config: <Not sure what it does>,
           canFly: <boolean on whether the camera has wings>,
       },
       viewOnly: <boolean determining editability>,
       collection_id: <id of collection that the scene belongs to>
    },
    createTime: <date/time scene was intially created>,
    updateTime: <date/time of last update to the scene>
}
```
        