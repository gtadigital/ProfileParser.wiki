## Dependencies

* [3M Mapping tool](https://m3.ethz.ch/3M/) to create the mapping file
* Mapping files available [here](https://github.com/gtadigital/mapping)
* Generator policy available [here](https://github.com/gtadigital/mapping/tree/main/generator_policy)
* X3ML engine available [here](https://github.com/isl/x3ml/releases)

## How to transform

* Clone the mapping repo

```bash
$ git clone https://github.com/gtadigital/mapping
```
* Download the executable [x3ml-engine-2.0.0-exejar.jar](https://github.com/isl/x3ml/releases/download/2.0.0/x3ml-engine-2.0.0-exejar.jar) 
* Open the terminal and type ```java -jar x3ml-engine-2.0.0-exejar.jar``` to have the list of the arguments.
* An example of a command is ``` sudo java -jar x3ml-engine-2.0.0-exejar.jar --input '#_../Repo/GTA/grp-data/E74_Group/v1.2/XML/Folder1' --policy ../Repo/GTA/mapping/generator_policy/generator-policy.xml --x3ml ../Repo/GTA/mapping/E74_Group/V1.2/Mapping19.x3ml --output E74_1_1.2.rdf``` where:
  * --input refers to the folder where the XML files are stored
  * --policy refers to the folder where the generator policy file is
  * --x3ml refers to the ```.x3ml``` mapping file created by 3M
  * --output refers to the resulting RDF file  


