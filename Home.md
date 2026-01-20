Welcome to the AIESDA Wiki
AIESDA (Artificial Intelligence based Earth System Data Assimilation) is a next-generation framework designed to integrate AI Foundation Models into traditional Numerical Weather Prediction (NWP) and Data Assimilation (DA) workflows.

The goal of this project is to provide a seamless, decoupled bridge between cutting-edge AI forecast outputs and rigorous DA engines like JEDI.

🗺 Documentation Navigation

[1. Core Architecture](https://www.google.com/search?q=https://github.com/NCMRWF/aiesda/wiki/Architecture)

[2. The Model Passport System](https://www.google.com/search?q=https://github.com/NCMRWF/aiesda/wiki/Model-Passport)

[3. Model Registry & Mappings](https://www.google.com/search?q=https://github.com/NCMRWF/aiesda/wiki/Model-Registry)
Technical details for supported models and how to add new ones.

Dynamical Systems: Bharat and Mithuna.

AI Models: GraphCast, Pangu-Weather, FourCastNet, and Prithvi.

Radiation Models: CRTM and RTTOV.

[4. JEDI & UFO Integration](https://www.google.com/search?q=https://github.com/NCMRWF/aiesda/wiki/JEDI-Bridge)
How to use dalib.py to prepare backgrounds for observation operators.

Generating GeoVaLs from AI outputs.

Variable renaming and coordinate standardization.

🏗 System Overview Diagram
AIESDA acts as a central hub, ensuring that data from any source is authenticated and standardized before it reaches the data assimilation cycle.

🛠 Contribution Guide
We welcome contributions to the library!

Fork the repository.

Create a Feature Branch.

Ensure all new models are registered in aidadic.py with a full Multi-Factor Passport.

Submit a Pull Request.