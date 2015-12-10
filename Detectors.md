# Detectors

Here is a list of types of detectors supported by the raytracer. Detectors require "type" and "name". 

+ AllDetector

## Detailed desciptions

### AllDetector

Registers all ray crossings of this detector. The data is saved to a file.


----------
### ZemaxRayfile

Registers all ray crossings of this detector. The data is saved to a binary file. 

Format is:
```
char header[314],radpwr[f8],wavelength[f8],location[3,f8],direction[3,f8],surface[char8]
```


#### Required:

+ ```includeOnlyNormalDirection```: Number 0,-1,1 indicating whether the rays to normal direction should be included.
    // _includeOnlyNormalDir < 0 : include rays that are going against
    //                              surface normal
    // _includeOnlyNormalDir > 0 : include rays that are going towards
    //                              surface normal
    // _includeOnlyNormalDir = 0  : include all rays
+ ```stopRays```: Bool. Stop rays at surface

----------