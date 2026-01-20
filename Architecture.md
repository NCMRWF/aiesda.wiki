Understand the decoupled design of AIESDA.



[1. The Model Passport System](https://github.com/NCMRWF/aiesda/wiki/Model-Passport)

[2. JEDI Interface for Data Assimilation Engine](https://github.com/NCMRWF/aiesda/wiki/JEDI-Bridge)

🏗 System Overview Diagram
AIESDA acts as a central hub, ensuring that data from any source is authenticated and standardized before it reaches the data assimilation cycle.

aidadic.py: The "Source of Truth" for all mappings and grid definitions.

aidaconf.py: The orchestration layer and workflow manager.

scilib.py: Tools for scientific evaluation and validation.