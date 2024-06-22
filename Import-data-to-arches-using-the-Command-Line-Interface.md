# Import data to arches using the Command Line Interface

Importing data into Arches on the docker implementation differs slightly from the direct installation. The difference comes from the way docker handles storage (called volumes). 

There are two steps in importing the data:
- uploading the data file to the server
- importing the data file to arches application

in this page we will address each separately but first a little background 

## Background

The current implementation is using docker which isolates each component of Arches in its own "container". The container acts as an isolated machine this makes the maintenance and upgrade of the system much easier. However access to the storage inside the container is not as straight forward as copying the files using bitwise. The container has access to specific directories on the main machine. These directories are mounted inside the container in specific locations too. Arches app container has a mounted volume located at `/home/arches-admin/arches_data` on the server and mounted to `/arches_data` inside the container


## Uploading data file to the server:
I have created folders inside the `arches_data` folder `export_data`, `import_data`, `migration_data` and `import_logs`. In the `migration_data` there are two more folders `business_data` and `reference_data`. 
- copy old business_data (migrated from the old server) to the following directory `/home/arches-admin/arches_data/migration_data/business_data` using the same method of drag and drop on BitWise. 

## Importing the data to Arches
Importing the data to Arches will require the use of the `manage.py` utility provided by Django. However this utility is accessible only from inside the `arches-app` container.

- activate a terminal inside the arches container by running the following command `docker exec -ti arches bash` this will land you inside the directory `/arches_app/arches_proj` which has the `manage.py` inside. 
- The data will be located in `/arches_data/migration_data/business_data` folder inside the container.
- Run the import command as usual. *There is no need to activate an environment*. The command should look something like this 
```
python manage.py packages -o import_business_data -s '/arches_data/migration_data/business_data/source_file.csv' -c '/arches_data/migration_data/business_data/mapping_file' -ow 'overwrite' --bulk_load
```
- We can modify the command to capture the output log too
```
python manage.py packages -o import_business_data -s '/arches_data/migration_data/business_data/source_file.csv' -c '/arches_data/migration_data/business_data/mapping_file' -ow 'overwrite' --bulk_load 2>&1 | tee /arches_data/migration_data/import_logs/log_name.txt
```