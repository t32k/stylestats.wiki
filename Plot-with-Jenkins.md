## Jenkins

### Required Plugins

+ [Git Plugin - Jenkins - Jenkins Wiki](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin)
+ [NodeJS Plugin - Jenkins - Jenkins Wiki](https://wiki.jenkins-ci.org/display/JENKINS/NodeJS+Plugin)
+ [Plot Plugin - Jenkins - Jenkins Wiki](https://wiki.jenkins-ci.org/display/JENKINS/Plot+Plugin)

### Jenkins Configure System

Install `stylestats`, global or local. This is global install.

![](http://i.imgur.com/IZU8NqV.png)


### Build

You must output to `csv` file. 

![](http://i.imgur.com/KiggC6u.png)

```sh
stylestats path/to/stylesheet.css -e csv -c path/to/.stylestatsrc > stats.csv
```

### Post-build

![](http://i.imgur.com/9F87CCC.png)


## GitHub

Optional, You configure Web Service Hook if you use GitHub.

![](http://i.imgur.com/Ev1FN6g.png)

## Plot Result

Example reports:

### File Size
![1c0cwgo.png (750×450)](http://i.imgur.com/1c0cwgo.png)

### Style Info
![kF0CLWt.png (750×450)](http://i.imgur.com/kF0CLWt.png)