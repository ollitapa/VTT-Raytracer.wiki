# JSON Parameters

This page contains all the relevant JSON-parameters to run the raytracer. First the basic structure of the configuration json-file is presented. More detailed description of required key-value-pairs for different geometrical objects and materials are also shown.

## Configuration json

Structure of the json-file has three main parts. ```general```, ```geometry```, ```materials``` and  ```sources```. All are lists of dictionaries except ```general``` which is a single dictionary.

## ```general```

This is the part that defines general settings of the tracer. No required keys. 

+  ```"maxIterations"``` : Number of iterations by the ray before it is cut out.
+  ```"maxThreads"``` : Maximum number of threads used to trace the rays.
+  ```"DoNotTrace"``` : If this option is present, then only build model but do not start tracing.

## ```geometry```

List of geometrical objects. First object on the list should be the simulation domain with ```"insideOf":"None"``` and all subsequent objects should be nested inside of this object. 
#### Required parameters for all geometrical objects

+ ```"name"```: Unique name.
+ ```"insideOf"```: Name of the object this object is inside of. "None" if this is the simulation domain object.
+ ```"location"```: [x,y,z] location vector.
+ ```"type"```: Type of object. [Geometrical objects](Geometrical-objects)
+ ```"material"```: Name of the material this object is made of. [Material types](Material-types)

#### Optional parameters for all geometrical objects

+ ```"surfaceProperties"```: List of surface properties. They require "type" and "name".  [Surface Properties](Surface-properties)
+ ```"detectors"```: List of detectors. They require "type" and "name" and "insideOf".  [Detectors](Detectors)


## ```materials```

+ ```"name"```: Unique name.
+ ```"type"```: Type of object. [Material objects](Material-types)



## ```sources```
List of sources that can emit rays
#### Required parameters for all source objects

+ ```"name"```: Unique name.
+ ```"insideOf"```: Name of the object this object is inside of.
+ ```"rays"```: Number of rays the source emits.
+ ```"type"```: Type of object. [source objects](Source-objects)
+ ```"wavelengths"```: [...] List of wavelengths the source emits.
+ ```"intensities"```: [...] List of intensities.


### Example
```json
{
    "general": {
        "maxIterations": 1000,
        "maxThreads": 100
    },
    "sources": [
        {
            "name": "Source1",
            "type": "DirectionalPoint",
            "rays": 10000,
            "insideOf": "Air",
            "direction":[0,0,1],
            "location":[0.5,0.5,-1],
            "wavelengths": [450],
            "intensities":[1]
        }
    ],
    "geometry": [
        {
            "name": "Air",
            "location": [
                0,
                0,
                0
            ],
            "type": "Sphere",
            "radius": 2,
            "material": "Air",
            "insideof": "None",
            "surfaceProperties": [],
            "detectors": [
                {
                    "type": "AllDetector",
                    "name": "Pallo"
                }
            ]
        },
        {
            "name": "Case",
            "type": "Cuboid",
            "wx": 1,
            "wy": 1,
            "wz": 1,
            "location": [
                0,
                0,
                0
            ],
            "material": "Stuff",
            "insideof": "Air",
            "origin": "BaseCorner"
        }
    ],
    "materials": [
        {
            "name": "Air",
            "type": "Clear",
            "refractiveIndex": 1.0
        },
        {
            "type": "GeneralFluorescence",
            "name": "Stuff",
            "phosphorEfficiencies": [
                0.77
            ],
            "particleDensities": [0.000000003],
            "distributionData": "miedata.hdf5",
            "refractiveIndex": 1.0,
            "absorptionSpectrumFilenames":["Abs_GREEN.dat"],
            "excitationSpectrumFilenames":["EX_GREEN.dat"],
            "cumulativeEmissionSpectrumFilenames":["Cumul_EM_GREEN.dat"],
            "saveAbsorptionDistribution":true,
            "numberOfFluorescentParticles":1,
            "exAndEmDataOffsets":[1],
            "multipleFluorescence": false
        }

    ]
}
```
