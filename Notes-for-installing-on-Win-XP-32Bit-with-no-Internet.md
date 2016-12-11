You need the following to get started:
- https://repo.continuum.io/archive/Anaconda3-2.2.0-Windows-x86.exe
- https://anaconda.org/anaconda/qt/5.6.0/download/win-32/qt-5.6.0-vc9_0.tar.bz2
- https://anaconda.org/anaconda/pyqt/5.6.0/download/win-32/pyqt-5.6.0-py34_0.tar.bz2
- https://anaconda.org/anaconda/git/2.9.3/download/win-32/git-2.9.3-0.tar.bz2
- A folder, `batch-iv-analysis.git`, that is a mirror of this repo
  - `git clone --mirror https://github.com/greysAcademicCode/batch-iv-analysis.git`

All in one go then:
```
wget https://repo.continuum.io/archive/Anaconda3-2.2.0-Windows-x86.exe
wget https://anaconda.org/anaconda/qt/5.6.0/download/win-32/qt-5.6.0-vc9_0.tar.bz2
wget https://anaconda.org/anaconda/pyqt/5.6.0/download/win-32/pyqt-5.6.0-py34_0.tar.bz2
wget https://anaconda.org/anaconda/git/2.9.3/download/win-32/git-2.9.3-0.tar.bz2
git clone --mirror https://github.com/greysAcademicCode/batch-iv-analysis.git
```

Then:

1. Copy all those things to the target machine
1. Install Anaconda from the above .exe
1. Run `Anaconda Prompt` and type

 ```bash
conda install *.bz2
git clone batch-iv-analysis.git
cd batch-iv-analysis
python batch-iv-analysis.py
```
