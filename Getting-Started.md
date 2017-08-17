## Fast development start

### Checkout the source
```
$ git clone git@github.com:cyberFund/cyber-markets.git
$ cd cyber-markets/
```
### Import Cyber.Markets
Import project using `build.gradle` gradle.

### Run local kafka
```bash
cd devops/
docker-compose up -d
```


## Fast local start

### Checkout the source
```
$ git clone git@github.com:cyberFund/cyber-markets.git
$ cd cyber-markets/
```

### Build projects
```bash
./gradlew clean :stream-api:installDist
./gradlew clean :connectors:installDist
```

### Run local kafka
```bash
cd devops/
docker-compose up -d
```

### Run cyber.markets
```bash
stream-api/build/install/stream-api/bin/stream-api
connectors/build/install/connectors/bin/connectors

```
