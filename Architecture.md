---
| [⬅️ Back](https://github.com/NCMRWF/aiesda/wiki/Home) | [🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home) | [Next ➡️](https://github.com/NCMRWF/aiesda/wiki/Management-Automation) |
| :--- | :---: | ---: |
---




<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/a483fa35-d321-4588-841d-669d25213a94" />


### Directory Structure inside the container path
```
/ (Root)
├── app/
│   ├── work/               <-- MOUNTED from $(pwd) on Host
│   │   ├── your_script.py
│   │   └── data_files/
│   └── lib/                <-- MOUNTED from ${BUILD_DIR}/lib on Host
│       └── aiesda/         <-- Your Python Package Root
│           ├── __init__.py
│           ├── VERSION
│           ├── requirements.txt
│           ├── pylib/      <-- Added to PYTHONPATH
│           ├── pydic/      <-- Added to PYTHONPATH
│           ├── nml/
│           └── yaml/
├── usr/
│   └── local/
│       └── [JEDI STACK]/   <-- Pre-installed in the Base Image
│           └── ufo/        <-- The UFO C++/Python bindings
└── etc/
    └── bash.bashrc         <-- Contains the JEDI path exports
```

## 🏗 System Overview

AIESDA acts as a central hub, ensuring that data from any source is authenticated and standardized before it reaches the data assimilation cycle.

Understand the decoupled design of AIESDA, which consist of five major components as listed below.

### [1. The Model Passport ](https://github.com/NCMRWF/aiesda/wiki/Model-Passport)

The gatekeeper of the framework, verify the fingerprint and footprint of the model credential. Before any file is processed, it must present its "credentials." 

The Passport verifies:

Identity: Is this file recognized by aidadic.py?

Biometrics: Do the vertical pressure levels match the model's known fingerprint?

Integrity: Is the resolution correct and is the data free of NaN values?

### [2. Dynamical Model Interface](https://github.com/NCMRWF/aiesda/wiki/Dynamical-Model-Interface)

Located in dynlib.py, these interfaces handle the specific quirks of NWP systems like Bharat and Mithuna. They manage settings for the complexity domain and resolution variants of ocean-atmosphere coupled model families using the concept of class and inheritance.

### [3. Artificial Intelligence Interface](https://github.com/NCMRWF/aiesda/wiki/Artificial-Intelligence-Interface)

Located in ailib.py, these bridges handle the output of foundation models. Since AI models often use different naming conventions (e.g., 2t vs air_temperature), these interfaces use the Registry to perform automated renaming and level standardization.

### [4. Data Assimilation Engine](https://github.com/NCMRWF/aiesda/wiki/Data-assimilation-Engine)

The dalib.py module contains the JEDI Model Bridge. It translates standardized AI/NWP states into GeoVaLs and IODA formats, allowing the data to be ingested by the JEDI/UFO observation operators.

### [5. Scientific Toolbox](https://github.com/NCMRWF/aiesda/wiki/Scientific-Toolbox)

The scilib.py module provides the evaluation layer. Once assimilation is complete, this toolbox is used to calculate bias, RMSE, and anomaly correlation coefficients to verify the "value-add" of the AI background.



---
| [⬅️ Back](https://github.com/NCMRWF/aiesda/wiki/Home) | [🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home) | [Next ➡️](https://github.com/NCMRWF/aiesda/wiki/Development-Roadmap) |
| :--- | :---: | ---: |
---
