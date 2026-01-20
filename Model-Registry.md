# 📋 Model Registry & Mappings

The `aidadic.py` file serves as the **Source of Truth** for the AIESDA framework. It centralizes all technical specifications, allowing the `ModelPassport` to validate incoming data and the `JEDIModelBridge` to standardize variables for assimilation.

### 🏛 The Structure of a Registry Entry

Each model entry in the `MODEL_REGISTRY` contains the "genetic code" required to handle that specific data source:

* **`interface_class`**: Directs the orchestrator to the correct Python class (in `ailib` or `dynlib`) to handle file-specific preprocessing.
* **`required_vars`**: A mandatory checklist of physical variables needed for a valid forecast state.
* **`vertical_levels`**: A key pointing to a list of pressure levels (in hPa) used for biometric fingerprinting.
* **`mapping`**: A dictionary that translates model-specific shortnames (e.g., `spfh`) to JEDI-standard names (e.g., `specific_humidity`).



---

### 🌐 Supported Citizens

| Model Type | Key Models | Vertical Strategy |
| :--- | :--- | :--- |
| **Dynamical** | Bharat, Mithuna | High-resolution hybrid levels / Sigma coordinates. |
| **AI Foundation** | GraphCast, Pangu, FourCastNet | Fixed pressure levels (e.g., 13 or 37 levels). |
| **Radiation** | CRTM, RTTOV | Standard coefficient levels (e.g., 100-level profiles). |

---

### 🛠 Adding a New Model to the Registry

To extend AIESDA to support a new model, you only need to update the `MODEL_REGISTRY` in `aidadic.py`. No changes to the core `ModelPassport` logic are required.

```python
"new_model_name": {
    "interface_class": "ailib.NewModelInterface", # Path to the handler class
    "required_vars": ["t", "q", "u", "v"],         # Variables that must be present
    "horizontal_res": 0.1,                         # Expected grid spacing (deg)
    "vertical_levels": "standard_grid_key",        # Key for the pressure level list
    "allow_nans": False,                           # Strict check for missing data
    "mapping": {                                   # { JEDI_NAME : MODEL_NAME }
        "air_temperature": "t",
        "specific_humidity": "q",
        "eastward_wind": "u",
        "northward_wind": "v"
    }
}
```

---
[⬅️ **Back**](https://github.com/NCMRWF/aiesda/wiki/Model-Passport) | [🏠 **Home**](https://github.com/NCMRWF/aiesda/wiki/Home) | [**Next** ➡️](https://github.com/NCMRWF/aiesda/wiki/Dynamical-Model-Interface)



---
| [⬅️ Back](https://github.com/NCMRWF/aiesda/wiki/Model-Passport) | [🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home) | [Next ➡️](https://github.com/NCMRWF/aiesda/wiki/Dynamical-Model-Interface) |
| :--- | :---: | ---: |


Technical details for supported models and how to add new ones.

Dynamical Systems: Bharat and Mithuna.

AI Models: GraphCast, Pangu-Weather, FourCastNet, and Prithvi.

Radiation Models: CRTM and RTTOV.

aidadic.py: The "Source of Truth" for all mappings and grid definitions.

## 🛠 Adding a New Model to the Registry
To register a new model, update the `MODEL_REGISTRY` in `aidadic.py`:
```python
"new_model_name": {
    "interface_class": "ailib.NewModelInterface",
    "required_vars": ["t", "q", "u", "v"],
    "horizontal_res": 0.1,
    "vertical_levels": "standard_grid_key",
    "allow_nans": False,
    "mapping": {"air_temperature": "t", ...}
}
```

[Next](https://github.com/NCMRWF/aiesda/wiki/Dynamical-Model-Interface)

[Back](https://github.com/NCMRWF/aiesda/wiki/Model-Passport)

[Home](https://github.com/NCMRWF/aiesda/wiki/Home)