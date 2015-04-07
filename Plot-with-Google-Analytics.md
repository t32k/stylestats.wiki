![](http://i.imgur.com/YD18HVi.png)

GAER allows you to store your data object and monitor the data history using [Measurement Protocol](https://developers.google.com/analytics/devguides/collection/protocol/v1/devguide). 

```shell
$ gaer -t UA-xxxxx-xx -r reportName path/to/data.json
  Sending [||||||||||||||||||||||||] 100%
  Success: The data is sent to UA-xxxxx-xx
```

## Install

```shell
npm install -g gaer
```
+ [t32k/gaer](https://github.com/t32k/gaer)


## Integrate

```shell
stylestats -f json -n path/to/css/file.css | gaer -t UA-xxxxxxx-x -r ReportName
```
