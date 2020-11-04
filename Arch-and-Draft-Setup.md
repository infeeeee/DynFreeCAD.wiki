<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Prerequisites](#prerequisites)
  - [1. Install pip](#1-install-pip)
  - [2. Install PySide2](#2-install-pyside2)
  - [3. Install six](#3-install-six)
- [Usage](#usage)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

To use Arch and Draft commands in Dynamo `ApiLoaderArch.dyn` have to be run instead of the regular `ApiLoader.dyn`.

## Prerequisites

### 1. Install pip

Source: [Customizing Dynamo's Python 3 installation · DynamoDS/Dynamo Wiki · GitHub](https://github.com/DynamoDS/Dynamo/wiki/Customizing-Dynamo's-Python-3-installation)

This is just an extract, from this tutorial.

1. Download get-pip.py: [Installation - pip 20.2.4 documentation](https://pip.pypa.io/en/stable/installing/)
2. Copy it to: `%localappdata%\python-3.8.3-embed-amd64`

**Or** if you have [curl ](https://curl.haxx.se/windows/)installed, you can get it via cmd:

```batch
cd %localappdata%\python-3.8.3-embed-amd64
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
```

than install it:

```batch
cd %localappdata%\python-3.8.3-embed-amd64
echo import site>> python38._pth
.\python get-pip.py
```

### 2. Install PySide2

```batch
.\python .\Scripts\pip.exe install PySide2
```

### 3. Install six

```batch
.\python .\Scripts\pip.exe install six
```

## Usage

If you installed this packages, open Dynamo, (restart if it's already open). Open `ApiLoaderArch.dyn`, you should get a FreeCAD API successfully loaded message. You can use Arch and Draft nodes from DynFreeCAD now.
