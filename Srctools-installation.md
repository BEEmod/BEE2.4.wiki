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
- Visual Studio 2019-2020 (optional, necessary for compiling)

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

If you installed Visual Studio, you can run this directly to install srctools:

`python3 setup.py install`

If you did not install Visual Studio, you will have to make a slight modification to setup.py

Remove lines 35-46 of setup.py (the ext_modules section)
> Remove the following lines:
```py
ext_modules=cythonize([
    Extension(
        "srctools._tokenizer",
        sources=["srctools/_tokenizer.pyx"],
        # extra_compile_args=['/FAs'],  # MS ASM dump
    ),
    Extension(
        "srctools._cy_vtf_readwrite",
        sources=["srctools/_cy_vtf_readwrite.pyx"],
        # extra_compile_args=['/FAs'],  # MS ASM dump
    ),
]),
```
***

### compile the postcompiler
`python3 -m PyInstaller postcompiler.spec`

