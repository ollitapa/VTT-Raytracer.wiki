# Types of materials 

List of materials supported by the tracer.

+ Clear
+ GeneralScatterer
+ GeneralFluorescense
+ RandomBulkScatter
+ Opaque

## Detailed description

### Clear

A clear material, where the ray will travel in straight lines.

```json
        {
            "name": "Stuff",
            "type": "Clear"
        }
```

----------

### Opaque

Opaque material where the rays cannot travel.

```json
        {
            "name": "Stuff",
            "type": "Opaque"
        }
```

----------

### GeneralScatterer

Bulk scattering with general scattering. Uses scattering cross sections to find mean free path. Phase function of scattering direction has to be also provided for the object. 

#### Required:

+ ```refractiveIndex```: Refractive index of the material.
+ ```distributionData```: File path to the data (hdf5-format) that contains wavelength dependent scattering cross sections and phase functions for each particle type.
+ ```particleDensities```: a list of particle densities [1/um^3].


The wavelength dependent scattering cross sections and phase functions are stored in a HDF5-format file. The file should have following format:

+ ```/particleDiameter```: 1D array of particle diameters. [double]
+ ```/particleID```: 1D array of particle ids. [int]
+ ```/wavelengths```: 1D array of wavelengths for witch the scattering parameters are calculated.
+ ```/particleData```:
  * ```/particleData/XX```: A group for each particle ID. XX = str(/particleID int)
     + ```/particleData/XX/crossSections```: 1D array of effective cross sections [double] length must be the same as ```/wavelengths``` 
     + ```/particleData/XX/inverseCDF```: 2D array of inverse of cumulative scattering phase function. Each column represents wavelength and each row is uniformly distributed polar scattering angle theta.   
    
The phase function and cross sections can be calculated by a number of different theories. For small particles one can use the Rayleigh-theory. Mie-theory could also be used. Calculation code is provided in the python environment pyraytracer. The following pictures also illustrate the required file structure and phase function shape.
<img src="https://github.com/ollitapa/VTT-Raytracer/blob/master/doc/wiki_images/MieFile1.PNG" width="60%">
<img src="https://github.com/ollitapa/VTT-Raytracer/blob/master/doc/wiki_images/MieProcess.PNG" width="60%">
<img src="https://github.com/ollitapa/VTT-Raytracer/blob/master/doc/wiki_images/MieProcess2.PNG" width="60%">

----------

### RandomBulkScatter

Bulk scattering with random directions.

#### Required:

+ ```refractiveIndex```: Refractive index of the material.
+ ```meanFreePath```: Mean free path of the ray.

```json
        {
            "name": "Stuff",
            "type": "RandomBulkScatter",
            "refractiveIndex": 1.5,
            "meanFreePath": 0.1
        }
```

----------
