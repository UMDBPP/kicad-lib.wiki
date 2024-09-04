This KiCad library provides a convenient place to store KiCad symbols and footprints used in multiple projects. Below are instructions on how to use the library.

### Adding to a git repo
The best way to add this to another git repository is to clone is as a submodule. This is very similar to just cloning it as a repository but lets git manage it in special ways since having git repos inside of other repos can get messy.

You can add this repo as a submodule with `git submodule add --branch main https://github.com/UMDBPP/kicad-lib.git`

If you are cloning a repo with that contains this one as a submodule, you need to run `git submodule update --init --recursive` which will pull all of the proper data down for use. Otherwise the directory will be empty

### Adding in KiCad
This is pretty much just like any other KiCad library.

1. Click "Symbol Editor" on the main project screen

![image](https://github.com/user-attachments/assets/144cd2db-71af-4f7f-9102-1da943a88dfb)

2. Click "Add library"

![image](https://github.com/user-attachments/assets/3fe2ca76-f2c5-462f-bcc6-dff3c37e2c92)
 
3. Click "Project" and then "Ok"

![image](https://github.com/user-attachments/assets/d7ac836d-53dc-4a14-b758-7e8490a1c7e9)

4. Navigate to where you added the library as a submodule and select the "BPP_Lib.kicad_sym" file

![image](https://github.com/user-attachments/assets/c74d5dbd-0f92-415a-8f76-53f7d3277911)

5. Click "Footprint Editor" on the main project screen

![image](https://github.com/user-attachments/assets/7da449d8-451c-4fa1-9015-6d5f8a2e0c44)

6. Click "Add Library"

![image](https://github.com/user-attachments/assets/00134e76-c3a4-48d1-bc7c-b0ef4fab518e)

7. Then, just like with the symbol library, navigate to where you added the library as a submodule but select the "BPP_Lib.pretty" folder this time


