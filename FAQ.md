Frequently asked questions and issues are summed up here

**Issue:** PyBAR crashes complaining that the progress bar does not have adaptive ETA

**Solution:** Make sure you have onyl the python package _progressbar-latest_ installed and not _progressbar_. The installed python packages can be seen with the console command:
```pip list```.
Progressbar can be uninstalled with
```pip uninstall progressbar```