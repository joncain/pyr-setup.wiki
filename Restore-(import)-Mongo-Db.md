You can import a Mongo Db from another environment if you so choose.

In the example below, I will demonstrate importing a file for the Monat Development environment.

### Bring up the mongo container

```
docker compose up mongo -d
```

### Prepare the import files

Create a sub-directory in the `pyr-mongo` directory (a sibling to your pyr directory) that matches the client environment.

In this case:

```
pyr-mongo/pyr_monat_development
```

Copy the import files into the newly created directory.

### Execute the import script

```
docker exec -it mongo bash -c '/root/drop_mongo_and_import.sh pyr_monat_development'
```

This is an interactive script and you will be prompted to confirm you actions.