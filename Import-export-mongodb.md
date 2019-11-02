# Import and export in mongodb

## Export

You can use the mongodump command to backup a database.

If you did setup basic security on your mongodb instance, then the command to use could look like this :
`./mongodump --host=<server_url_or_ip> --port=<daemon port> --username="<username>" --password="<password>" --db=<db_to_dump> --authenticationDatabase="<auth_db_name>"`

This will save all the database in the folder 'dump' located in the same folder as mongodb. For windows environments, that would typically be 'C:\Program Files\MongoDB\Server\4.0\bin'.
If you wish to specify another destination folder, you can use the option '--out=<path>' to specify where to write the output.

### References:
[mongodump man](https://docs.mongodb.com/manual/reference/program/mongodump/#bin.mongodump)

## Import

In order to import a database, you will have to use mongorestore.

Then again, if you did setup basic security on your mongodb instance,the command to use could look like this :
`./mongorestore --host=<server_url_or_ip> --port=<daemon port> --username="<username>" --password="<password>" --authenticationDatabase="<auth_db_name>" --db=<dest_db> <path_to_dump_folder>`

### References:
[mongorestore man](https://docs.mongodb.com/manual/reference/program/mongorestore/#bin.mongorestore)