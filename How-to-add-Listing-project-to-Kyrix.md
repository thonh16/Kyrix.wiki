This project is simulating 200.000 listings in Vietnam. To download sql file, please visit release attached files [here](https://github.com/it2011-advanced-database/Kyrix/releases/tag/v1.0.1).

## Run Listing project

- Change directory to `compiler/examples/listing`.
```shell
cd compiler/examples/listing
```
- Import database.
```shell
../../../docker-scripts/load-sql.sh listing.sql --dbname real_estate
```
- Copy the compile script into the working directory.
```shell
cp ../../../docker-scripts/compile.sh compile.sh
```
- Make the compile script runnable. 
```shell
chmod +x compile.sh
```
- Add project to Kyrix application. 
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

- Then we can see Listing project at `http://<host>:8000/`