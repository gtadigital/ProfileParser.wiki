## Dependencies:

1. [Python3](https://www.python.org/download/releases/3.0/)
2. Virtual Environment

## How To Use:

* Clone the repository and go into the directory

```bash
# Clone the repository:
$ git clone https://github.com/gtadigital/ProfileParser.git
```
 A new folder ```ProfileParser```will be created

* Go into the new folder:

```bash
# Go into the repository
$ cd ProfileParser
```
* Install Virtual Environment

```bash
# Type the command
$ python3 -m venv .venv
```
* Activate the Virtual Environment

```bash
# Type the command
$ source .venv/bin/activate
```

* Install the dependencies

```bash
# Type the command
$ pip install -r requirements.txt
```

* Run the script with arguments:

```bash

# Help documentation
$ python3 Parser1.0.py --help

OR

# Run the script
$ python3 Parser1.0.py --sourcePath "your source path" --targetPath "your target path" --xslt "~/ProfileParser/Profiles/(Archival_Object, BuiltWorks, Digital_Object, Group, Person, Place)"
```

## Output:

* Resulting XML files will be saved in the targetPath in folders of a maximum size of 8MB