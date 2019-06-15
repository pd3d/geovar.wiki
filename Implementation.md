> **NOTE** The following steps are irrelevant to the operating system

1. #**Create a _constrained part_ using Onshape's configurations**
> **NOTES:**
> * Constraints can be imposed to an **Onshape** document through **configuration variables**
> * Here we recommend the use of **configurations** as these feature _default_, _minimum_, and _maximum_ value parameters
   > * To learn how to implement **configurations**, follow this Onshape [tutorial](https://www.onshape.com/videos/introducing-onshape-configurations)

2.  **Generate Onshape API Access and Secret keys**
    1.  Log into Onshape's [developer portal](https://dev-portal.onshape.com/keys)
    2.  Select `Create new API key`
    3.  Select all the permissions required by your application

> **NOTE** GEOVAR only requires permission to: **read your documents**, **write to your documents**, and **delete your documents and workspaces**. 

3.  **Create a file using a text editor like Notepad**
    1.  Within the file, type the following information;
        ```
        creds:
            access_key: *******YOUR API KEY*******
            secret_key: *******YOUR API SECRET****
        ```

    2.  Replace the `*******YOUR API KEY*******` and `*******YOUR API SECRET****` sections with the keys retrieved from Onshape's developer portal

    3.  Save file within the **user directory** `C:\Users\<USER_NAME>\`, using the **filename** `.onshapepy.`

>   **NOTE** Both **periods** on the `.onshapepy.` name are necessary!

4. **Clone the _**geovar**_ repository**

5. **ENJOY!**