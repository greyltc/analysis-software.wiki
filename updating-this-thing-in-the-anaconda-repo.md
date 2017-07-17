```
export PATH="$HOME/miniconda3/bin:$PATH"
anaconda login
cd batch-iv-analysis
conda config --set anaconda_upload yes
conda build .
```