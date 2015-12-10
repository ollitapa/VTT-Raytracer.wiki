# Surface Properties

Here is a list of types of properties that can be attached to surfaces.
All properties require ```"name"``` and ```"type"```.
The properties are attached by default to all surfaces of the given object. You can attach them to individual surface by option: ```"attachedTo":[1,2,3]```. The list is the number-id of the surface, see [Geometrical objects](geom-objects).

+ Absorption
+ Isotropic
+ Lambertian
+ Mirror

## Detailed desciptions

### Mirror

A perfect mirror surface. No other options. Use Absorption property.

```json
{
      "type": "Mirror",
      "name": "Peilipinta"
}
```

----------

### Isotropic

Isotropic scattering surface. No other options.

```json
{
      "type": "Isotropic",
      "name": "Sirottajapinta"
}
```
----------

### Lambertian

Lambertian scattering surface. No other options.

```json
{
      "type": "Lambertian",
      "name": "Sirottajapinta"
}
```

----------

### Absorption

Absorption with a coefficient.

#### Required
+  ```"absorptionCoeficient"``` Between 0-1. Absorption is calculated by E = E_old * (1-absorptionCoeficient) 

#### Optional
+ ```"SaveAbsorptionDistribution": true``` The tracer will save absorption distribution to a vtp-file. Each absorption location is logged in 3d coordinates.

```json
{
      "type": "Absorption",
      "name": "absooorb",
      "attachedTo": [1,2],
      "absorptionCoefficient": 0.5,
      "SaveAbsorptionDistribution": true
}
```
