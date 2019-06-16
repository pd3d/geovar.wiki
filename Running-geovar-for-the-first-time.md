There are two ways of running/executing/using _**geovar**_:
* Command line
* Python IDE (e.g. IDLE3)

> **NOTES:**
> * A default input file and document are provided for demonstration/testing
> * The **Onshape** domcument is called [_permute_](https://cad.onshape.com/documents/46cf420076dee634faa36045/w/08ef97ea0438ee5398ad9d7f/e/1a7780ae5b5c17f0da8cff28)
> * The corresponding input XML matches the document name `/input/permute.xml`

# Command line
Execution through the command line or terminal allows the user to use the program [_flags_](https://github.com/pd3d/geovar/wiki/input-flags)

> **NOTE:** For more information go to the [_flags_ wiki page](https://github.com/pd3d/geovar/wiki/input-flags)

1. Go to the _**geovar**_ directory

2. Execute using **Python 3.x**
   ```
   python -m geovar -m [mode] -i [filename]
   ```
   **IF** using _permute_, you may use;
   ```
   python -m geovar -m 1 -i permute
   ```
   Using `mode = 1`, _**geovar**_ will generate **27 geometric variants**
   
   **ELSE** using;
   ```
   python -m geovar -m 2 -i permute
   ```
   Using `mode = 2`, _**geovar**_ will generate **27 geometric variants and meshes**

![Command Line Execution](https://github.com/pd3d/geovar/blob/master/media/fig_geovar_cmd.PNG)

   ```
   Table: Output files by mode and type
   ----------------------------------------
   Mode | File Type | # of files
   -----|-----------|---------------------- 
   1-3    STL         27
   2-3    EDGE        27
   2-3    ELE         27
   2-3    FACE        27
   2-3    MESH        27
   2-3    SMESH       27
   2-3    VTK         27
   ```

# Python IDE
Execution through the Python IDE allows full editing control of **_geovar_**, but input parameters may have to be hard-coded as defaults

1. Open your **Python 3.x** IDE

2. Open the **_geovar.py_** script or module

3. Press `F5` or `Run > Run Module`

![IDE Execution](https://github.com/pd3d/geovar/blob/master/media/fig_geovar_idle.PNG)