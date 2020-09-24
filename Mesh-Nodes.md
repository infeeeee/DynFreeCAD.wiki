### Cube

Creates a FreeCAD mesh cube

### Insert

import a mesh to FreeCAD. Supported formats: `stl`, `ast`, `bms`, `obj`, `off`, `iv`, `ply`. 

Be careful, the the import will be placed to the root of the document!

Use `Object.AddtoGroup` with `list.map` to add them to a group.

See example ImportMesh.dyn.

### MeshFromPoints

Create a FreeCAD Mesh from a list of Dynamo Points:

![](https://raw.githubusercontent.com/infeeeee/DynFreeCAD/master/Screenshots/MeshFromMeshToolkit.png)

See [MeshFromMeshToolkit.dyn](https://github.com/infeeeee/DynFreeCAD/blob/master/Examples/MeshFromMeshToolkit.dyn "MeshFromMeshToolkit.dyn") in the `Examples` folder.


