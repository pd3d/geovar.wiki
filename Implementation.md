> **NOTE** The following steps are irrelevant to the operating system

1. **Create a _constrained part_ using Onshape's configurations**
> **NOTES:**
> * _You may skip generating your own part and, instead, use [permute]_(https://cad.onshape.com/documents/46cf420076dee634faa36045/w/08ef97ea0438ee5398ad9d7f/e/1a7780ae5b5c17f0da8cff28)
> * Constraints can be imposed to an **Onshape** document through **configuration variables**
> * Here we recommend the use of **configurations** as these feature _default_, _minimum_, and _maximum_ value parameters
   > * To learn how to implement **configurations**, follow this Onshape [tutorial](https://www.onshape.com/videos/introducing-onshape-configurations)
   > * **permute** is the example Onshape part available to test the implementation of **GEOVAR**. Search for **permute** within Onshape's public domain and create a copy for testing and validation

![Permute Cylinder]()

2.  **Generate Onshape API Access and Secret keys**
    1.  Log into Onshape's [developer portal](https://dev-portal.onshape.com/keys)
    2.  Select `Create new API key`
    3.  Select all the permissions required by your application
    > **GEOVAR** only requires permission to: **read your documents**, **write to your documents**, and **delete your documents and workspaces**.

<img align="center" src="https://github.com/pd3d/geovar/blob/win3/media/fig_keys.PNG">    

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

5. **ENJOY!**