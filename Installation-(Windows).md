# Introduction
The following steps will cover the installation of the _**geovar**_ program on a Windows system

> **NOTES:**
> * _**geovar**_ was written in **Python 3.x**
> * _**geovar**_ has been tested in **Python 3.7**

# Installation

1. Install the latest version of **Python 3.x**
   * Ensure to [download](https://www.python.org/downloads/release/python-373/) and install the **64-bit** version of **Python 3.x**
   * ADD **Python 3.x** to your system's PATH variable 

1. Using the Windows Command Prompt, install the following packages
   ```
   python -m pip install -U pip
   python -m pip install onshapepy
   python -m pip install numpy
   python -m pip install lxml
   python -m pip install pexpect
   python -m pip install vtk
   ```


1. Clone the _**geovar**_ GitHub [repo](https://github.com/pd3d/geovar)