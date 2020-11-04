<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [<img title="" src="./images/library-action.svg" alt="Action" width="20"> Action](#img-title-srcimageslibrary-actionsvg-altaction-width20-action)
  - [AddToGroup](#addtogroup)
  - [Move](#move)
  - [MoveByVector](#movebyvector)
  - [RemoveObject](#removeobject)
  - [Rotate](#rotate)
  - [RotateByVectorAndPoint](#rotatebyvectorandpoint)
  - [SetPropertyByName](#setpropertybyname)
- [<img title="" src="./images/library-query.svg" alt="Query" width="20"> Query](#img-title-srcimageslibrary-querysvg-altquery-width20-query)
  - [Document](#document)
  - [GetPropertyValueByName](#getpropertyvaluebyname)
  - [ID](#id)
  - [Label](#label)
  - [Name](#name)
  - [Placement](#placement)
  - [Properties](#properties)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## <img title="" src="./images/library-action.svg" alt="Action" width="20"> Action

### AddToGroup

Add an object to a group.

### Move

Move a FreeCAD object by given coordinates. You have to plug numbers to the connectors.

### MoveByVector

Move a FreeCAD object by a vector. You have to plug a Dynamovector to the Vector receptor!

### RemoveObject

Deletes an object from the FreeCAD document.

### Rotate

Rotate a FreeCAD object. Center coordinates are the origin of the rotation, axis is the main axis you are rotating around, degree is the degree you want to rotate the element. 

### RotateByVectorAndPoint

Rotate a FreeCAD object around a Dynamo Point and a Dynamo vector. See [MoveRotatePartCubes.dyn](https://github.com/infeeeee/DynFreeCAD/blob/master/Examples/MoveRotatePartCubes.dyn "MoveRotatePartCubes.dyn") in Examples folder for real life usage!

**The point is relative to the element you are rotating!** So if you rotate around a point which is at (0,0,0) it will rotate the element around its origin!

### SetPropertyByName

Sets a property of a FreeCAD object. Check available properties with the Object.Get.GetPropertyValueByName or with Object.Get.Properties nodes. 

## <img title="" src="./images/library-query.svg" alt="Query" width="20"> Query

### Document

Gets the FreeCAD document of the object.

### GetPropertyValueByName

Gets the value of a property of an object,

### ID

Gets the numberical ID of an object

### Label

Gets the Label of an object

### Name

Gets the immutable name property of an object.

### Placement

Gets the placement of an object. The base, rotation and matrix outputs are the same as the placement output, but separated for easier management.

### Properties

List all properties and property values of a FreeCAD object. Ouputs a dictionary, where the keys are the proprty names, values are the property values.
