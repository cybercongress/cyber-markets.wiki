## Contents
1. <a href="#building">Building</a>

<a name="building" />

## Running

 Checkout the source :

```
$ git clone git@github.com:Netflix/Hystrix.git
$ cd Hystrix/
```

 To do run you need Java 8 or later. You can skip providing rethink properties, if they are same as below.

```
./gradlew bootRun -Drethink.host="127.0.0.1" -Drethink.port=28015
```

