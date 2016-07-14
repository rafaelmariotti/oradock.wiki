These examples are listed in ``examples/examples.sh`` file.


        /opt/oradock/bin/oradock.py create image img_test:1.0 pass123 -o /tmp/database/

Creates an Oracle Database image called ``img_test:1.0`` with root and oracle password ``pass123``, using Oracle install binary files located at ``/tmp/database`` directory.

        
        /opt/oradock/bin/oradock.py create database dbtest1,dbtest2 pass123 20,30 srv_test1,service_test2 -i img_test:1.0 -C container-dbtest

Creates two empty database called ``dbtest1`` and ``dbtest2``, with sys and system password ``pass123`` for both, configuring ``20%`` of server memory to SGA & PGA structures for the first database and ``30%`` of server memory for the second,  and configuring the main service as ``srv_test1`` for the first database and ``service_test2`` for the second, using image ``img_test:1.0`` to create the container


        /opt/oradock/bin/oradock.py restore dbtest1,dbtest2 50,20 srv_dbtest1,service_dbtest2 -b /backup/dbtest1/bkp19990101,/backup/dbtest1/bkp20001231 -D /u01/oradata -A abc123 -S xyz456 -B s3://backups/dbtest1/bkp19990101_0000,s3://backups/dbtest2/backup20001231_1200 -s dbtest2_spfile.bkp

Restore two backups from dbtest1 and dbtest2 databases, using ``50%`` of server memory to SGA & PGA structures for the first database and ``20%`` of server memory for the second, configuring the main service as ``srv_dbtest1`` for the first database and ``service_dbtest2`` for the second, downloading backup files from ``s3://backups/dbtest1/bkp19990101_0000`` and ``s3://backups/dbtest2/backup20001231_1200`` buckets (using ``abc123`` and ``xyz456`` credentials), saving it in ``/backup/dbtest1/bkp19990101`` and ``/backup/dbtest1/bkp20001231`` directories, looking for a backup spfile called ``dbtest2_spfile.bkp`` while restoring, saving all database files (datafiles, tempfiles, spfiles, etc) inside ``/u01/oradata/dbtest1`` and ``/u01/oradata/dbtest2`` directories

        /opt/oradock/bin/oradock.py restart dbtest1 30 service_db_test_one -D /database -p 1522

Restart a database container called ``dbtest1``, using ``30%`` of server memory to SGA & PGA structures, configuring the main service as ``srv_dbtest1``, looking for all database files (datafiles, tempfiles, spfiles, etc) inside ``/database/dbtest1`` directory, listening on port 1522

_**Observation: You can use the default image to create your containers, it was specially designed by me!**_