## Dependencies

1. [Python3](https://www.python.org/download/releases/3.0/)

## How To Use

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
* Create the Virtual Environment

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
$ python3 profileParser.py --help

OR

# Run the script
$ python3 profileParser.py --sourcePath "your source path"  --xslt "~/ProfileParser/Profiles/main_transformation/main_sheet.xsl"
```

## Output

* Resulting XML files will be saved in ```~/ProfileParser/output/(E78, E53, E21, E22, E74, D1)```