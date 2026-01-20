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