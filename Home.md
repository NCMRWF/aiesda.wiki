
---
| [⬅️ Back](https://github.com/NCMRWF/aiesda/wiki/Home) | [🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home) | [Next ➡️](https://github.com/NCMRWF/aiesda/wiki/Architecture) |
| :--- | :---: | ---: |
---

# Artificial Intelligence based Earth System Data Assimilation (AIESDA)

Welcome to the AIESDA Wiki

AIESDA (Artificial Intelligence based Earth System Data Assimilation) is a next-generation framework designed to integrate AI Foundation Models into traditional Numerical Weather Prediction (NWP) and Data Assimilation (DA) workflows. The goal of this project is to provide **Data Assimilation engine** based on JEDI and to bridge it seamlessly with **Dynamical Forecast Systems** (Bharat, Mithuna) as well as cutting-edge **AI Foundation Models** (GraphCast, Pangu-Weather, etc.).


![unnamed](https://github.com/user-attachments/assets/7028f2ae-f08e-4c39-bdf9-46bdbe2d9937)


## 🚀 ***Key Features***

**Modular and Object Oriented Design**

**Seperation of concern**

**Entry Level Data Identity Verification**



## 🛠 Installation
```bash
git clone https://github.com/NCMRWF/aiesda.git
cd aiesda
./install.sh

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
## 🗺 **Documentation Navigation**

[🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home)

[🏗️ Architecture](https://github.com/NCMRWF/aiesda/wiki/Architecture)

[🪜 Development Roadmap](https://github.com/NCMRWF/aiesda/wiki/Development-Roadmap)

[🛠 Contribution Guide](https://github.com/NCMRWF/aiesda/wiki/Contribution-Guide)




---
| [⬅️ Back](https://github.com/NCMRWF/aiesda/wiki/Home) | [🏠 Home](https://github.com/NCMRWF/aiesda/wiki/Home) | [Next ➡️](https://github.com/NCMRWF/aiesda/wiki/Architecture) |
| :--- | :---: | ---: |
---
