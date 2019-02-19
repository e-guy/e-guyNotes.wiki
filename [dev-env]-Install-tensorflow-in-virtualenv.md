# Install tensorflow in virtualenv
###
- [Check tensorflow-gpu and cuda&cudnn support](https://www.tensorflow.org/install/source#tested_build_configurations)
- [Check cuda and cudnn version](https://medium.com/@changrongko/nv-how-to-check-cuda-and-cudnn-version-e05aa21daf6c)

### 1. Activate venv
```
```

### 2. Install tensorflow
```
(py2.7venv) $ pip install tensorflow==1.8.* --no-cache-dir
```

### 3. Check tensorflow
```
```

###4. Uninstall tensorflow
```
(py2.7venv) $ pip uninstall tensorflow-gpu protobuf --yes
```
Check wheather "tensorflow" related folders exit under ~/py_venv/py2.7venv/lib/python2.7/site-packages/, if id does, remove them.