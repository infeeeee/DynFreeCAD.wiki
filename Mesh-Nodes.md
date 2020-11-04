## <img title="" src="./images/library-create.svg" alt="Create" width="20"> Create

### Cube

Creates a FreeCAD mesh cube

### Insert

import a mesh to FreeCAD. Supported formats: `stl`, `ast`, `bms`, `obj`, `off`, `iv`, `ply`. 

Be careful, the the import will be placed to the root of the document!

Use `Object.AddtoGroup` with `list.map` to add them to a group.

*TODO: Check if AddToGroup works without list.map*

See example [ImportMesh.dyn](https://github.com/infeeeee/DynFreeCAD/blob/master/Examples/ImportMesh.dyn).

### MeshFromPoints

Create a FreeCAD Mesh from a list of Dynamo Points. Use tris of points, as a list of lists., with a similar layout:

```
list
    0 List
        0 Point
        1 Point
        2 Point
    1 List
        0 Point
        1 Point
        2 Point
    2 List
        0 Point
        1 Point
        2 Point
    ...
```

The node will fail if an unordered list of points is submiutted.

See [MeshFromMeshToolkit.dyn](https://github.com/infeeeee/DynFreeCAD/blob/master/Examples/MeshFromMeshToolkit.dyn "MeshFromMeshToolkit.dyn") in the `Examples` folder.

![](https://raw.githubusercontent.com/infeeeee/DynFreeCAD/master/Screenshots/MeshFromMeshToolkit.png)
