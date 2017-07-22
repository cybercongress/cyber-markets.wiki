### Fast development start
## Run local RethinkDb using docker

```
docker run --name cm-rethink \
    -p 28015:28015 \
    -p 29015:29015 \
    -p 8081:8080 \
    -v "$PWD:/data" \
    -d rethinkdb
```

## Running Cyber.Markets

 Checkout the source :

```
$ git clone git@github.com:cyberFund/cyber-markets.git
$ cd cyber-markets/
```

 To do run you need Java 8 or later. You can skip providing rethink properties, if they are same as below.

```
./gradlew bootRun -Drethink.host="127.0.0.1" -Drethink.port=28015
```

