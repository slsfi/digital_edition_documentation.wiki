# Automatic Publishing of XML
The automation of publishing XML may be done on the server-side, within the Digital Editions API project.

A simple cronjob may be added to run the process on a scheduled basis.

`*/5 * * * * /var/www/topelius_files/publisher.sh topelius -i`

The Publisher script contains several options that may be accessed by `./publisher.sh --help`