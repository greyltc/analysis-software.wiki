### How to generate a standalone release package (for windows/OSX)
---
1. Follow the install instructions for the platform from the README.md here.
  - Make sure you can run the program directly with `python batch-iv-analysis.py` before proceeding
1. run `pip install pyinstaller`
1. run `pyinstaller --hidden-import=scipy.linalg --hidden-import=scipy.linalg.cython_blas --hidden-import=scipy.linalg.cython_lapack --hidden-import=scipy.integrate --hidden-import=h5py._errors --hidden-import=h5py.defs --hidden-import=h5py.utils --hidden-import=h5py.h5ac --hidden-import=h5py._proxy --hidden-import=tkinter.filedialog --icon icon.ico batch-iv-analysis.py` in the project directory
  - The standalone release files will be in a newly created folder called `dist`
  - These files can then be copied to another computer to run the tool there

#### Gotchas
1. __"Intel MKL FATAL ERROR: Cannot load mkl_intel_thread.dll."__ on processing a file:  
  Copy all of the .dll files in site-packages/numpy/core to the same folder as the .exe  
  `copy ..\..\python-3.4.4\Lib\site-packages\numpy\core\*.dll dist\batch-iv-analysis\.`
