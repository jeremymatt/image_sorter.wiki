Rudimentary image viewer with configurable keyboard shortcuts to sort images  
![image](https://github.com/jeremymatt/image_sorter/assets/32210294/82cb2a65-5521-4d99-99ca-a9592b25fbec)

Instructions:  
1. Clone git repository  
2. Add repository to path variable  
3. rename "example_settings.py" to "settings.py"  
4. Add entries to the "move_dict" and "keep_mode_move_dict" in "settigns.py" to define keyboard shortcuts for sorting images in either absolute sort or relative sort mode.  Absolute sort moves images to pre-defined absolute directories.  Relative sort mode defines directory structures relative to each images source directory.
4. "conda env create -f viewer.yml" should create a conda environment with the necessary packages  
5. entering "viewer -h" in the command prompt will print the following help menu:  
![image](https://github.com/jeremymatt/image_sorter/assets/32210294/7e2c60c5-1d0c-4bcb-9ee1-099dcd471b9a)
6. entering "viewer" in the command prompt will run the image viewer with default settings loaded from settings.py  
7. alt+m in the viewer window will toggle the following menu window:  
![image](https://github.com/jeremymatt/image_sorter/assets/32210294/bbe01b0e-a82a-40d0-a19e-ad6dba5888c2)
