
---
| [⬅️ Back](https://github.com/NCMRWF/aiesda/wiki/Home) | [🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home) | [Next ➡️](https://github.com/NCMRWF/aiesda/wiki/Architecture) |
| :--- | :---: | ---: |
---


Welcome to the AIESDA Wiki

AIESDA (Artificial Intelligence based Earth System Data Assimilation) is a next-generation framework designed to integrate AI Foundation Models into traditional Numerical Weather Prediction (NWP) and Data Assimilation (DA) workflows. ***AIESDA*** is a robust framework designed for **Data Assimilation engine** based on JEDI to bridge seamlessly with **Dynamical Forecast Systems** (Bharat, Mithuna) as well as **AI Foundation Models** (GraphCast, Pangu-Weather, etc.).


The goal of this project is to provide a seamless, decoupled bridge between cutting-edge AI forecast outputs and rigorous DA engines like JEDI.

### **Documentation Navigation**

[🗺 Architecture](https://github.com/NCMRWF/aiesda/wiki/Architecture)

## 🛠 Installation
```bash
git clone https://github.com/NCMRWF/aiesda.git
cd aiesda
pip install -r requirements.txt
```



## 🚦 ***Quick Start***
```Python

import xarray
from aidaconf import ModelPassport

# Load a raw forecast file
ds = xarray.open_dataset("pangu_forecast.nc")

# Identify and Verify via Passport
interface = ModelPassport.identify(ds)

# Standardize for JEDI
standard_ds = interface.prepare_state(ds)

---
```

[🛠 Contribution Guide](https://github.com/NCMRWF/aiesda/wiki/Contribution-Guide)




---
| [⬅️ Back](https://github.com/NCMRWF/aiesda/wiki/Home) | [🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home) | [Next ➡️](https://github.com/NCMRWF/aiesda/wiki/Architecture) |
| :--- | :---: | ---: |
---
