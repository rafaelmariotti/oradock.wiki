# 1. Download backup from s3

You can download your backup files while restoring a database using 4 parameters:

* ``--s3-access-key`` set your AWS access key to access your bucket
* ``--s3-secret-key`` set your AWS secret key to access your bucket
* ``--s3-bucket`` choose each s3 bucket for each database you want to restore, separated by comma
* ``--backup-directory`` directory where your backups will be stored

# 2. spfile and control files

While restoring a database, you can change the spfile and control files name that oradock will search for inside your backup directory, using two parameters:

* ``--spfile-name`` change the spfile name that restore option will search for
* ``--control-file-name`` change the control file name that restore option will search for

Observation: if you are restoring 2 databases inside the same container, both database backup files must have the same name (you cannot choose two names separated by comma in those parameters)

# 3. Memory

While creating, restoring and even restarting a database, you can always change the database memory that each instance will use by changing the ``MEMORY`` argument, which  is represented by a percent value and can be separated by comma (for each database).

# 4. Main service

While creating, restoring and even restarting a database, you can always change the main service that each instance will use by changing the ``SERVICE_NAME`` argument, which can be separated by comma (for each database).

# 5. Listener conf

While creating an image, or creating, restoring and even restarting a database, you can always change the listener config by modifying the ``/opt/oradock/conf/listener/listener_template.ora`` file. Be aware that any change may affect your database access and others containers. The modification of this file is not recommended, but can be always done.

# 6. Crontab

While creating, restoring and even restarting a database, you can always set a new crontab config that each container will use. This configuration only happens at the container creation time, which will not overwrite the container crontab config ever again. After that, all crontab modifications must be done inside the container.