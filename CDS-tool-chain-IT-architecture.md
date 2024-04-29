# CDS tool chain IT-architecture

The "3LGM²-Tool" software is used for modeling the CDS tool chain IT-architecture:

Homepage: https://www.3lgm2.de/en/
Download-Link: https://www.3lgm2.de/en/Downloads/3LGM2_Tool/
3LGM² is an acronym for 3-Layer Graph-based Metamodel. It is a methodology for modeling information system architectures in the healthcare sector. Modeling takes place on 3 layers:
* Domain Layer (DL): (enterprise) functions, object types
* Logical Tool Layer (LTL): application systems, interfaces, communication links, databases
* Physical Tool Layer (PTL): Hardware, such as servers, network components, etc.

Further information on the methodology can be found at https://www.3lgm2.de/en/Meta_Model.

## domain layer
![domain layer](https://github.com/medizininformatik-initiative/INTERPOLAR/assets/11329281/26c09aff-cd97-4f4c-ade3-06fba37b4260)

Object types (elipsis) involved. <br>
Functions (rectangles) of the CDS tool chain. <br>
Colors:
* Green: MII, e.g. CDS object types.
* Turkis: CDS tool chain ingesting and processing.
* Gray: CDS tool chain information (object type).
* Light blue: CDS tool chain presenting and collection data incl. information for / from Frontend.
* White: Funktions supported in a later version.

Arrow from object type to function: The function interprets the object type. <br>
Arrow from function to object type: The function processes/creates the object type. <br>
Back and forth arrow: The functions interprets as well as processes/creates the object type.

## logical tool layer
![logical tool layer](https://github.com/medizininformatik-initiative/INTERPOLAR/assets/11329281/114feb1c-a87b-445a-8ff5-d47c8ee68d22)

Application systems (rounded rectangles) with their invoking (circles), reacting (triangles) interfaces and storage relationships (yellow barrels). Arrows indicate a communication relationship initiated by a invoking interface to a reacting interface. <br>
The numbers illustrate a typical sequence of transactions. 

## physical tool layer
![physical tool layer](https://github.com/medizininformatik-initiative/INTERPOLAR/assets/11329281/12919f2b-afce-48a4-95ce-cf024ffdb8bb)

Rectangles are physical or virtual data processing components. There are 3 device classes defined in the model:
* Yellow: virtual machine
* Light violet: docker compose setup
* Green, light blue, gray: docker container
Arrows indicate a communicate relationship, e.g. between docker containers. They indicate a part-of as well as a virtualizes / is virtualized by relationship between components of a different device class.

## 3-layer view (incl. inter-layer relationships)
![3-layer view](https://github.com/medizininformatik-initiative/INTERPOLAR/assets/11329281/f961838b-f738-47b8-9f93-bee5db8cea71)


