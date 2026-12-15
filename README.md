# py15926
Lightweight Python toolkit for normalizing ISO 15926-14 compatible data models into RDF graphs.

`py15926` takes structured tabular data, such as .csv, JSON, then outputs clean **ISO 15926-14** Turtle or JSON-LD. Furthermore, this toolkit uses fuzzy RDL look-up to resolve vendor abbreviations such as "Centrif. Pump", or plain text terms such as "kW", into canonical `PCA_*` URIs while matching to a valid taxonomy branch such as `list:PhysicalOjbect`, or `lis:UnitOfMeasure`.

When extended across equipment tags, sub-assemblies, and process streams, the resulting graph can represent an entire plant's structure. Every pump, valve, and line from raw feed inlet to product outlet **can be traced**.

---
