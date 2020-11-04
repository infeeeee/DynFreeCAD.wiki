<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Node categorizing and naming](#node-categorizing-and-naming)
- [Acknowledgments](#acknowledgments)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Welcome to the DynFreeCAD wiki!

This is the official documentation of DynFreeCAD. If you have some questions, open an issue!

## Node categorizing and naming

The top level categories match the correspondinig FreeCAD workbench.

After the top level usually there are 3 subcategories: Create, Query, Action.

- <img title="" src="./images/library-create.svg" alt="Create" width="15"> **Create**: This nodes create a new element in FreeCAD

- <img title="" src="./images/library-action.svg" alt="Action" width="15">**Action**: This nodes modify someething in FreeCAD, so no new element is created. Action nodes doesn't have a subcategory, because Dynamo defaults to the Action subcategory. However file names contain the Action subcategory.

- <img title="" src="./images/library-query.svg" alt="Query" width="15"> **Query**: This nodes get some data from FreeCAD, you can use this data in Dynamo

This sub-subcategories are created only when there are a lot of nodes in that category, so it's possible that they are not existing everywhere.

## Acknowledgments

- Subcategory images are copied from Dynamo source code: [GitHub - DynamoDS/Dynamo](https://github.com/DynamoDS/Dynamo)
