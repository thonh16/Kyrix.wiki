*Note that all below steps must done on the same machine. Please check latest release at [link](https://github.com/it2011-advanced-database/Kyrix/releases/v1.0.1).*


## Build asah/pg11-plv8 image.

This image is required to run Kyrix project.
To build this image, please follow below steps.

- Clone source from https://github.com/it2011-advanced-database/docker-pg11-plv8 to your local.
```shell
git clone https://github.com/it2011-advanced-database/docker-pg11-plv8
```
- Change directory to source root folder.
```shell
cd docker-pg11-plv8
```
- Build and tag new docker image as `asah/pg11-plv8`.
```shell
docker build -t asah/pg11-plv8 . -f Dockerfile-pg11-plv8
```


## Run Kyrix application.

- Clone source from https://github.com/it2011-advanced-database/Kyrix to your local.
```shell
git clone https://github.com/it2011-advanced-database/Kyrix
```
- Change directory to root folder.
```shell
cd Kyrix
```
- Use `docker compose` to start Postgres Database first.
```shell
docker-compose up -d db
```

- Open new terminal and jump into Kyrix root folder.
  - Download `nba_db_psql_v3.sql` file from released files.
  - Import sql file to `nba` database.
```
./docker-scripts/load-sql.sh ./nba_db_psql_v3.sql --dbname nba
```

- Use `docker compose` to start `Kyrix` application.
```shell
docker-compose up -d kyrix
```
- Add NBA project to Kyrix.
  - Change directory to nba folder.
    ```shell
    cd compiler/examples/nba
    ```
  - Copy the compile script into the working directory.
    ```shell
    cp ../../../docker-scripts/compile.sh compile.sh
    ```
  - Make the compile script runnable. 
    ```shell
    chmod +x compile.sh
    ```
  - Add nba project to Kyrix application. 
    ```shell
    sudo ./compile.sh listings.js

    ### Output
    # connected
    # connected
    # project table created
    # old project record deleted
    # new project record inserted
    # { host: 'localhost',
    #   port: '8000',
    #   path: '/project',
    #   method: 'POST',
    #   headers: { 'Content-Type': 'application/x-www-form-urlencoded' } }
    # Response: Good, updating main project.
    ```
- Open new terminal to see the logs of `Kyrix` application.
```shell
docker logs -f kyrix_kyrix_1
```
- Wait till below message.
```text
Serving /project
New project definition coming...
There is diff that requires recomputing indexes. Shutting down server and recomputing...
Precomputing...
Done precomputing!
Completed recomputing indexes. Server restarting...
Backend server started...
*** done! Kyrix ready at: http://<host>:8000/
```
- Then we can access Kyrix at `http://<host>:8000/`
