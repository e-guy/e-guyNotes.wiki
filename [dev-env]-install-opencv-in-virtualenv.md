# Summary to install opencv in virtualenv

### 1. Install opencv-python in unbuntu
```
```

### 2. Copy cv2.xxx.so into venv->python->packages
```
$ cp /usr/lib/python2.7/dist-packages/cv2.x86_64-linux-gnu.so ~/py_venv/py2.7venv/lib/python2.7/site-packages
```
  (you may find cv2.xxx.so in another place.)

### 3. Check opencv under venv
```
$ source ~/py_venv/py2.7venv/bin/activate
(py2.7venv) $ python -c "import cv2; cv2.namedWindow('test'); cv2.waitKey(0); cv2.destroyAllWindows()"
``` 
