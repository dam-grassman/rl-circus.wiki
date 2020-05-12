## Jupyter Notebook Cheatsheet

Add a new env to jupyter notebook kernels

```cmd
pip install --upgrade ipykernel
source activate myenv
python -m ipykernel install --user --name myenv --display-name "Python (myenv)"
```

Remark : to check which python is running : 
```python
import sys
print(sys.executable)
> /home/damien_grasset/anaconda3/envs/baselines/bin/python
> /home/damien_grasset/anaconda3/bin/python
``` 