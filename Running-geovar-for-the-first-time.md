There are two ways of running/executing/using _**geovar**_:
* Command line
* Python IDE (e.g. IDLE3)

> **NOTES:**
> * A default input file and document are provided for demonstration/testing
> * The **Onshape** domcument is called [_permute_](https://cad.onshape.com/documents/46cf420076dee634faa36045/w/08ef97ea0438ee5398ad9d7f/e/1a7780ae5b5c17f0da8cff28)
> * The corresponding input XML matches the document name `/input/permute.xml`

# Command line
Execution through the command line or terminal allows the user to use the program _flags_

1. Go to the _**geovar**_ directory

2. Execute using **Python 3.x**
   ```
   python -m geovar -m [mode] -i [filename]
   ```
   **IF** using _permute_, you may use;
   ```
   python -m geovar -m 1 -i permute
   ```
   Using `mode = 1`, _**geovar**_ will generate **27 geometric variants** of the permute document
   
   **ELSE** using;
   ```
   python -m geovar -m 2 -i permute
   ```
