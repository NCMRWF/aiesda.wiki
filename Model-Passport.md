
---
| [⬅️ Back](https://github.com/NCMRWF/aiesda/wiki/Development-Roadmap) | [🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home) | [Next ➡️](https://github.com/NCMRWF/aiesda/wiki/Model-Registry) |
| :--- | :---: | ---: |
---


## 🛂 The Model Passport System

The Model Passport is the primary entry point for all data in the AIESDA framework. It implements a Zero-Trust verification pipeline, ensuring that every dataset is identified and validated before any computation—such as interpolation or data assimilation—begins. This prevents common failure points in JEDI/UFO cycles caused by inconsistent grids or corrupt values.

### 1. Identity Verification

The first tier of the passport scans the global metadata attributes of the NetCDF/GRIB file. It looks for recognized source tags (e.g., graphcast, pangu, bharat) defined in the MODEL_REGISTRY.

Method: Case-insensitive string matching against dataset.attrs.

Purpose: Provides a fast initial lookup to determine which interface to load.

### 2. Biometric Fingerprinting

To prevent "Identity Theft" (where metadata might be misleading), the Passport performs a biometric check of the vertical coordinate system. Since different models use specific pressure level sets (e.g., 13 levels for Pangu vs. 37 levels for ERA5), the passport compares the actual values.

Method: numpy.allclose(data_levels, registry_levels, atol=1e-3) after sorting.

Purpose: Uniquely identifies models based on their vertical "fingerprint," even if metadata is missing.

### 3. Strict Integrity Audit

Once identity is established, the passport runs a mandatory "Health Check" on the data:

Horizontal Resolution: Validates that the mean dx and dy match the expected resolution (e.g., 0.25° for global AI models or 0.0625° for high-res Bharat).

Variable Completeness: Checks for the existence of all mandatory fields (e.g., ensuring specific humidity and surface pressure are present for UFO operators).

Strict NaN Check: Scans the arrays for NaN or Inf values. If found, the passport is "revoked," and the process is halted to protect the JEDI solver from divergence.


[Model Registry & Mappings](https://github.com/NCMRWF/aiesda/wiki/Model-Registry)

---
| [⬅️ Back](https://github.com/NCMRWF/aiesda/wiki/Development-Roadmap) | [🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home) | [Next ➡️](https://github.com/NCMRWF/aiesda/wiki/Model-Registry) |
| :--- | :---: | ---: |
---
