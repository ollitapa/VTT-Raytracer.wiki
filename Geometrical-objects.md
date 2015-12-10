# Geometrical objects

Here is a list of types of geometrical objects supported by the raytracer.

+ Cuboid
+ Shpere
+ Cone
+ RectSurface
+ ObjectSTL

## Detailed desciptions

### Cuboid

A cube.

<img src="https://github.com/ollitapa/VTT-Raytracer/blob/master/doc/wiki_images/Kuutio.jpg" width="60%">


#### Required:

+ ```wx```: width in x direction
+ ```wy```: width in y direction
+ ```wz```: width in z direction

----------

### Sphere

A sphere.

<img src="https://github.com/ollitapa/VTT-Raytracer/blob/master/doc/wiki_images/Pallo.jpg" width="60%">

#### Required:

+ ```radius```: Radius of the sphere.

```json
        {
            "name": "Air",
            "location": [
                0,
                0,
                0
            ],
            "type": "Sphere",
            "radius": 80,
            "material": "Air",
            "insideof": "None",
        }
```

----------

### Cone

A cone. Can be sharp or cut cone.

+ Surfaces: 
  0 : bottom
  1 : top
  2 : cone side 

<img src="https://github.com/ollitapa/VTT-Raytracer/blob/master/doc/wiki_images/Kartio.jpg" width="60%">

#### Required:

+ axialDirection: [ux,uy,uz] direction of the axis of the cone.
+ height: Height of the cone.
+ topRadius: Top radius of the cone. Should be  0 < r < bottomRadius.
+ bottomRadius: Bottom radius of the cone. r >= 0. Set 0 to get a sharp cone.

```json
        {
            "name": "Kartio",
            "location": [
                0,
                0,
                0
            ],
            "axialDirection": [0,0,1],
            "type": "Cone",
            "height": 10,
            "topRadius":10 ,
            "bottomRadius":3,
            "material": "PET",
            "insideof": "Air"
        }
```
----------

### ObjectSTL

An object desribed by STereoLithography (STL) file. The tracer can import STL-geometry. One file should describe one object. 

**Location-parameter DOES NOT work!**

#### Required:

+ ```filepath```: path to the stl-file
