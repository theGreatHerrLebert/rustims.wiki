Welcome to the rustims wiki!

We want to bring together the Rust programming language and ion-mobility mass spectrometry. But that's not all! Rustims
aims to be a general low-level framework for efficient data representation and processing but also comes with bindings
for either Python or Julia. We also provide a common interface that can be used from people 
with different backgrounds or language preferences. Rustims is designed to be fast, memory efficient and easy to use.
While the implemented data structures and algorithms are not necessarily limited to a single MS platform, so far we are 
focussing on timsTOF data from Bruker Daltonics.

Rustims is still in an early development stage, and we are happy about any feedback, suggestions or contributions.

It is structured into the following sub-projects:

- [mscore](https://github.com/theGreatHerrLebert/rustims/wiki/Mscore)
  Contains the core data structures for efficient data representation and processing.

- [rustdf](https://github.com/theGreatHerrLebert/rustims/wiki/Rustdf)
  Contains rust code to read from bruker TDF files.

- [pyims_connector](https://github.com/theGreatHerrLebert/rustims/wiki/Pyims_connector)
  Contains python bindings for the rustims core.

- [imsjl_connector](https://github.com/theGreatHerrLebert/rustims/wiki/Imsjl_connector)
  Contains julia bindings for the rustims core.

- [pyims](https://github.com/theGreatHerrLebert/rustims/wiki/Pyims)
  Contains python code that uses the pyims_connector to provide a high-level interface.

- [IMSJL](https://github.com/theGreatHerrLebert/rustims/wiki/IMSJL)
  Contains julia code that uses the imsjl_connector to provide a high-level interface.
