

- [apt-get installation](https://blog.csdn.net/qq_38310578/article/details/78363873)
- [aptitude installation](https://blog.csdn.net/fish0417/article/details/38413453)
- [ros package installation](https://blog.csdn.net/m0_37972797/article/details/86531041)
- [find-process-name-pid-number-linux](https://www.tecmint.com/find-process-name-pid-number-linux/)
- [linux-tutorial](https://www.runoob.com/linux/linux-tutorial.html)

### root
```
$ sudo su -
```
or,
```
sudo -i
```

### find [PATH] -name [FILE_NAME]
```
$ find /home -name tf18_for_portline*
```
fuzzy search is allowed

### tree -L [N] PATH
```
$ tree -L 2 /home 
```

### uninstall extral linux kernel
```
$ dpkg --get-selections |grep linux
$ sudo apt-get --purge remove linux-image-5.3.0-51-* linux-headers-5.3.0-51-* linux-module-5.3.0-51-generic
```


### pushd and popd
```
$ pushd src/xsens_ros_mti_driver/lib/xspublic && make && popd
```

### install sogou in ubuntu
[sogou installation in ubuntu18](http://blog.zedyeung.com/2018/08/05/Ubuntu-18-04-fcitx-chinese-input-setup-google-and-sogou/)

### nmap IP  
nmap -v -sP 192.168.1.0/24
