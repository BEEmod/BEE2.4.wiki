# THIS PAGE IS INCOMPLETE
## Srctools Installation
*This installation is targeted towards Python 3.4+*

### Required modules:
- `cython`
- `PyInstaller`
- `importlib_resources` **(install version 1.1.0 with `pip install importlib_resources==1.1.0`)**
- `aenum`

### Required programs:
- Python 3.4+
- Git (optional)
> TODO: does user need to install VS build tools 14?

## Installing:

### download srctools
###### with git:
`git clone https://github.com/TeamSpen210/srctools.git`
###### without git:
- go to [https://github.com/TeamSpen210/srctools](https://github.com/TeamSpen210/srctools) and download srctools
- unzip and place in a desired location (remember this location)

***

### install srctools
> Note: If you didn't use git, replace `/Users/[USERNAME]/srctools` with the path to your srctools folder

`cd /Users/[USERNAME]/srctools`

`python3 setup.py install`

***

### compile the postcompiler
`python3 -m PyInstaller postcompiler.spec`

