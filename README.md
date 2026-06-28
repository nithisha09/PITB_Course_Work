# Steps to Follow

## Pre-requisites

Your development environment needs to have the following pre-requisites configured:

### [Python 3.14.6](https://www.python.org/downloads/release/python-3146/)


#### Install and configure base tools

Then check that you have the correct version of Python installed for working with this repository:

```bash
pyenv install --skip-existing
```

This will skip the installation if you already have the relevant version, else will install. You should now be ready to work with the repository.

#### Create a virtual environment

Issue the following command to create a Python virtual environment: 

```bash
python -m venv .venv
.venv\Scripts\activate.bat
```

This creates a virtual environment directory in the current location, with the name ".venv", and ensures the environment is activated.

To get started, once you've created and activated a virtual environment (see previous section), then install the required Python libraries by issuing the following command in the terminal:

```bash
pip install -r requirements.txt
```

## To install new packages within venv and update requirements.txt file for future
```bash
pip install package_name
pip freeze > requirements.txt
```