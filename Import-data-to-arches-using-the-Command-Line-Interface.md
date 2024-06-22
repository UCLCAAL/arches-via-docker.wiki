# Import data to arches using the Command Line Interface

Importing data into Arches on the docker implementation differs slightly from the direct installation. The difference comes from the way docker handles storage (called volumes). 

There are two steps in importing the data:
- uploading the data file to the server
- importing the data file to arches application

in this page we will address each separately but first a little background 

## Background

The current implementation is using docker which isolates each component of Arches in its own "container". The container acts as an isolated machine this makes the maintenance and upgrade of the system much easier. However access to the storage inside the container is not as straight forward as copying the files using bitwise. The container has access to specific directories on the main machine. These directories are mounted inside the container in specific locations too. Arches app container has a mounted volume located at `/home/arches-admin/arches_data` on the server and mounted to `/arches_data` inside the container


## Uploading data file to the server:
I have created three folders inside the `arches_data` folder `export_data`, `import_data` and `migration_data`. In the `migration_data` there are two more folders `business_data` and `reference_data`. 
- copy old business_data (migrated from the old server) to the following directory `/home/arches-admin/arches_data/migration_data/business_data` using the same method of drag and drop on BitWise. 

## Importing the data to Arches




  
