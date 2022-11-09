# Create New Webots Objects

Webots simulation consists of 2 important files: `.wbt` and `.wbo`.

- `.wbt` is the world file that describes the environment. You can find it under the `ccbts_webots/worlds` folder of the project.
In the COCOBOTs simulation, a default industrial scene, including a UR3e on a base, is launched (`factory.wbt`) at first, with the objects and boards for pick and place following.

- `.wbo` are the objects to be added in a Webots scene.

Most of what's included in the COCOBOTs scene, comes from default Webots objects. All the Webots objects can be found [here](https://www.cyberbotics.com/doc/guide/objects).

The objects and boards for pick and place however, are custom-made. For custom-made objects, custom `.proto` files are needed, as described [here](https://cyberbotics.com/doc/guide/tutorial-7-your-first-proto). All the custom-made objects, along with their corresponding `CAD` (.sldprt) and `.stl` can be found in [this repository](https://github.com/ccbts/088_ccbts_objects)

The custom-made objects are spawned via the `ccbts_webots/resource/spec.yml` file, as described [here](https://github.com/ccbts/084_ccbts_utils/wiki/Webots-Objects-Spawner).

## Steps 

To create your own pick and place objects, follow these steps:

1) Design a CAD file of the object. For the COCOBOTs objects, `Solidworks` had been used. [FreeCAD](https://www.freecadweb.org/downloads.php?lang=de) is an open-source alternative, sufficient for our needs.

1) Export the design as `.stl`, and add it in the `ccbts_webots/protos/stl` folder

1) Copy paste the `Hex_Nut.proto` file (or any other proto) under the `ccbts_webots/protos` folder and change its fields accordingly. Under the geometry field, change the `url` path, to the path of the object's stl.

**Alternatively**, navigate to `File > Import 3D model file > Follow the procedure to import the model`. Then `Right click on the object > Export` to export it as a `.wbo` object and follow [this](https://cyberbotics.com/doc/guide/tutorial-7-your-first-proto) to turn it into proto. However this, instead of the `stl`, it will make use of IndexedFaceSet, which had some Physics issues.


1) Add the path of the `.proto` file in the `ccbts_webots/setup.py`, under `protos`.

1) Add the new custom-made object in the `spec.yml`.

