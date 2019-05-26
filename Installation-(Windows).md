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


### Windows
>   **NOTE** The following steps only apply to users and/or application using/running on a **Windows OS**

>   **WARNING** The following tests have only been tested/validated on **Windows 7 and 10**

>   **RECOMMENDED** Windows users may install Python through software suites like Anaconda, ultimately affecting path variables by prioritizing the suite's directoy during installation. To achieve best results, we recommend the removal of Anaconda from **PATH** or **remove the suite entirely**.

1.  **Install the latest version of [Python 3](https://www.python.org/downloads/windows/)**
    >   **NOTE** Make sure to add Python 3.x to the Windows **PATH** variable
    
    >   **RECOMMENDED** Check if Python 3.x was added to the **PATH** by executing `python` directly on the command prompt   

<img align="center" src="https://github.com/pd3d/geovar/blob/win3/media/fig_python_install.png">

2.  **Install the `onshapepy` module by typing the following in a command prompt**
    >   **NOTE** Remember to always run the command prompt as **administrator**
    ```
    python -m pip install --upgrade pip
    python -m pip install onshapepy
    ```
3.  **Install additional requirements using the command prompt**

    The following required packages are usually missing on the baseline Python 3.x installation;
    ```
    python -m pip install pexpect
    python -m pip install numpy
    ```
    >   **IF** Any additional **modules** are missing `ModuleNorFoundError: No module named '<module_name>'`, try installing said module in the command prompt `python -m pip install <module_name>`
    >   **NOTE** Missing modules `ModuleNorFoundError: No module named '<module_name>'` will be identified by IDLE
    
4.  **Create a file using a text editor like Notepad**
    1.  Within the file, type the following information;
        ```
        creds:
            access_key: *******YOUR API KEY*******
            secret_key: *******YOUR API SECRET****
        ```
    2.  Replace the `*******YOUR API KEY*******` and `*******YOUR API SECRET****` sections with the keys retrieved from Onshape's developer portal
    3.  Save file within the **user directory** `C:\Users\<USER_NAME>\`, using the **filename** `.onshapepy.`
        >   **NOTE** Both **periods** on the `.onshapepy.` name are necessary!

5. **ENJOY!**