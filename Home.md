# Welcome to the ANDS Harvester wiki!

The Harvester Service provides a service-oriented framework to support the processing and routing of content and metadata from a source Data Provider to a target application. It potentially makes management of distributed harvests simpler by providing a single harvest application which can service many clients wishing to perform harvesting without the overhead of writing their own embedded harvester.

## Installation

The ANDS Harvester requires Python 3.4 to be installed on the server. The [instructions](InstallPython34CentOS) on how to install Python 3.4 on a centOS machine is available for viewing.

The instruction will install the harvester in `/usr/local/harvester` with the harvested contents being in `/var/harvested_contents`

Checkout the repository
```
cd /usr/local/
sudo git checkout https://github.com/au-research/ANDS-Harvester.git harvester
```
Configure the ANDS Harvester
```
sudo cp myconfig.sample myconfig.py
sudo vim myconfig.py
```

Sample Configurations
```
test_limit = 99999 #provide an upper limit for all the harvested records, will go to this limit and then complete
polling_frequency = 30 #frequency for the harvester to write to the database and check for jobs, in seconds
max_up_seconds_per_harvest = 7200 #sets the upper limit time for a single harvest thread, terminate after this number of seconds
run_dir = '/usr/local/harvester/' #the current directory of the harvester
admin_email_addr = '' #the email address for the site admin, use for reporting
response_url = 'http://localhost/registry/import/put/' #URL to the import controller for the registry
data_store_path = '/var/harvested_contents'
java_home = '/usr/bin/java' #path to the java_bin
saxon_jar = '/usr/share/java/saxon8.jar' #path to the saxon library
db_host = <database host>
db_user = <database user>
db_passwd = <database password>
db = 'dbs_registry'
harvest_table = 'harvests'
harvester_specific_datasource_attributes = "'xsl_file','title','harvest_method','uri','provider_type','advanced_harvest_mode','oai_set', 'advanced_harvest_mode'"
```

Make sure the log directory is created and writable
```
cd /usr/local/harvester
sudo mkdir log
sudo chmod 777 -R log
```

Make sure the harvested contents directory is created and writable
```
cd /var/
sudo mkdir harvested_contents
sudo chmod 777 -R harvested_contents
```

Start the harvester with 
```
./startHarvester.sh
```

This script will run the harvester daemon in the background and will write logs to the given directory. The shell script is equivalent to `sudo /usr/local/bin/python3 harvester_daemon.py run > daemon_log.txt 2>&1 &`
