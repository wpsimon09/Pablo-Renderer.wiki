# Known assumptions to keep in mind during development
This list will keep the track of known assumptions that we have made. This also include naming conventions for files and paths.

## PBR Texture loading and naming conventions

**Location:** `PBRTextured.h` 

**Class purpose:** Load PBR materials from texture

**Assumption:** The constructor expects to receive path to the folder with PBR materials. eg.: albedo, roughness

**Naming convention:** We expect that the PBR materials are in the folder named like this

| Albedo | Metallic | Roughness | AO |
|--------|----------|:---------:|:--:|
| albedo | metallic | roughness | ao |

####  Example

**Path to the albedo material:** `Assets/Textures/PBR/albedo.png`
**Result: _OK_**

**Path to the albedo material:** `Assets/Textures/PBR/Albedo.png`
**Result: _not loaded_**

**Path to the albedo material:** `Assets/Textures/PBR/ALBEDO.png`
**Result: _not loaded_**

**Path to the albedo material:** `Assets/Textures/PBR/Gold/Gold1/albedo.png`
**Result: _OK_**





