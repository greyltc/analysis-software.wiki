### How to generate a standalone release package (for windows/OSX)
---
1. Follow the install instructions for the platform from the README.md here.
  - Make sure you can run the program directly with `python batch-iv-analysis.py` before proceeding
1. run `python setup.py build` in the project directory
  - The standalone release files will be in a newly created folder called `build`
  - These files can then be copied to another computer to run the tool there

#### Gotchas
1. cx_Freeze has some bug associated with scikit so that `python setup.py build` will give __ImportError: No module named 'scipy'__
  To fix it, modify cx_Freeze's hooks.py file, line 548, `finder.IncludePackage("scipy.lib")` to be `finder.IncludePackage("scipy._lib")`
  This file can be found in WinPython in `WinPython-32bit-3.4.4.2Qt5\python-3.4.4\Lib\site-packages\cx_Freeze`
1. __"Intel MKL FATAL ERROR: Cannot load mkl_intel_thread.dll."__ on processing a file:  
  Copy all of the .dll files in site-packages/numpy/core to the same folder as the .exe  
  `copy ..\..\python-3.4.4\Lib\site-packages\numpy\core\*.dll build\exe.win32-3.4\.`
