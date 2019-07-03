- [create conda env](https://blog.csdn.net/weixin_34004750/article/details/87751921)

# How to use coda

#### 0. install conda and activate env
```
$ 
```

#### 1. manage packages with conda


#### ref.
- create conda env from .yaml file
```
$ conda env create -f YOUR_CONDA_ENV.yaml 
```
this create an env in /home/YOURNAME/.conda/envs/, if you want to create an env. in /usr/local/minicanda2/envs/, run cmd blow at first.
```
$ sudo su -
```

- conda: command not found even if mini-conda is installed
```
$ source /usr/local/miniconda2/etc/profile.d/conda.sh
```
if miniconda is installed in /usr/local/miniconda2/ 