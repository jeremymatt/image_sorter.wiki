Rudimentary image viewer with configurable keyboard shortcuts to sort images.  Written to quickly organize and sort directories of unsorted and/or duplicated family photos.
![image](https://github.com/jeremymatt/image_sorter/assets/32210294/a3069bef-5cce-48f0-9926-261107ae39f4)


Instructions:  
1. Clone git repository  
2. Add repository to path variable  
3. rename "example_settings.py" to "settings.py"  
4. Add entries to the "move_dict" and "keep_mode_move_dict" in "settings.py" to define keyboard shortcuts for sorting images in either absolute sort or relative sort mode.  Absolute sort moves images to pre-defined absolute directories.  Relative sort mode defines directory structures relative to each images source directory.
4. "conda env create -f viewer.yml" should create a conda environment with the necessary packages  
5. entering "viewer -h" in the command prompt will print the following help menu:  
![image](https://github.com/jeremymatt/image_sorter/assets/32210294/7e2c60c5-1d0c-4bcb-9ee1-099dcd471b9a)
6. entering "viewer" in the command prompt will run the image viewer with default settings loaded from settings.py (although the active terminal directory needs to be the directory settings.py is located in) 
7. alt+m in the viewer window will toggle the following menu window:  
![image](https://github.com/jeremymatt/image_sorter/assets/32210294/bbe01b0e-a82a-40d0-a19e-ad6dba5888c2)

ToDo List:
1. Replace the current image and hash tracking system with a SQL database.  To reduce load times (as compared to reading lists of files using the os package) images and hashes are currently tracked by storing text files and pickled variables in each image source directory.  For example, the sample images provided in the repository are:  
![image](https://github.com/jeremymatt/image_sorter/assets/32210294/f2d67a32-b569-4d6e-b601-85e2ea00d1cf)  
2. Implement as a Raspberry Pi based digital picture frame.
3. Save transformed (e.g., rotated, cropped, brightened/darkened) versions of images