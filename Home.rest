#!/bin/sh
#
# ----------------------------------------------------------------------------------------
#
# Creates IredMail instance .  !!!  Must be run as real root !!!
#
# ----------------------------------------------------------------------------------------
# Useful docker commands
#
#  Delete all docker instance from the system 			:  	docker system prune -a                      
#  lists all docker containers 							:  	docker container ls -a                     
#  Start the iredmail docker service 					:  	docker start iredmail
#  Stop the iredmail docker service 					:  	docker stop iredmail
#  Restart the iredmail docker service 					:  	docker restart iredmail
#  Get shell access into the iredmail docker instance 	:	docker exec -it iredmail bash 
#
#  Search for files inside the docker instance example	:   find /var/lib/docker/* |grep 'mail.log'
#
#  Search for the create setting for the iredmail 		:	cat $(find /var/lib/docker/* |grep 'iRedMail.tips' |grep 'merged')
#  system once the docker instance is created 10 minutes
#  after running the install commands 
# ----------------------------------------------------------------------------------------

# ----------------------------------------------------------------------------------------
# create the directory just in case it has been deleted
mkdir /var/lib/docker/overlay2/l 
# ----------------------------------------------------------------------------------------
# Create a new directory or use any directory  
# you prefer. `/iredmail/` is just an example
mkdir /srv
mkdir /srv/iredmail         
rm -rf /srv/iredmail/* 
cd /srv/iredmail
touch iredmail-docker.conf
# ----------------------------------------------------------------------------------------
# ----------------------------------------------------------------------------------------
# ----------------------------------------------------------------------------------------
# Ired mail settings for the install script
#
server_ip_add="xxx.xxx.xxx.xxx"
server_hostname="hostname.com"
postmaster_pwd="your_pwd_12345576"
MYSQL_ROOT_PWD="your_pwd_4_msql_9854298629"

# ----------------------------------------------------------------------------------------
# These dns servers are Quad9 dns servers which automatically block a lot of 
# bad actors resolving dns  from bad places. 
# 
#  Big Plus Quad9 dns servers are cover by Swiss law and USA law................
#
#  Might not work if your server is in china then you have use a different set of dns server. 
DNS_Server_1="9.9.9.9"
DNS_Server_2="149.112.112.112"
#
# Ref
#		https://en.wikipedia.org/wiki/Quad9

# ----------------------------------------------------------------------------------------
#
# Find local Timezone by looking here https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
#
Time_zone="Europe/Dublin"
# ----------------------------------------------------------------------------------------
# ----------------------------------------------------------------------------------------
# ----------------------------------------------------------------------------------------
# text correction  , formating the text for the docker instance creation 
#
Time_zone_full='"TZ='$Time_zone'"'
Post_pwd_full='"POSTMASTER_PASSWORD={PLAIN}'$postmaster_pwd'"'
mysql_root_pwd_full='"MYSQL_ROOT_PASSWORD='$MYSQL_ROOT_PWD'"'
DNS_Server_1_full='"'$DNS_Server_1'"'
DNS_Server_2_full='"'$DNS_Server_2'"'
# ----------------------------------------------------------------------------------------
# ----------------------------------------------------------------------------------------
# Save Customisation setting to the iredmail-docker.conf
# 
#  See https://github.com/iredmail/dockerized/blob/master/settings.conf  for 
#  guidance of what settings you can hard set 
#
#  it is strongly suggested you do not use  MYSQL_USE_RANDOM_PASSWORDS=YES 
#  as this setting is not working and then your iredmail instance will not work
#  as the mail system can not talk to the back end mysql db as they not do not
#  matching passwords. 
#
echo HOSTNAME=mail.$server_hostname >> iredmail-docker.conf
echo FIRST_MAIL_DOMAIN=$server_hostname >> iredmail-docker.conf
echo FIRST_MAIL_DOMAIN_ADMIN_PASSWORD=$postmaster_pwd >> iredmail-docker.conf
echo MLMMJADMIN_API_TOKEN=$(openssl rand -base64 32) >> iredmail-docker.conf
echo ROUNDCUBE_DES_KEY=$(openssl rand -base64 24) >> iredmail-docker.conf
echo MYSQL_USE_RANDOM_PASSWORDS=NO >> iredmail-docker.conf
echo VMAIL_DB_ADMIN_PASSWORD=$(openssl rand -base64 30) >> iredmail-docker.conf
echo AMAVISD_DB_PASSWORD=$(openssl rand -base64 30) >> iredmail-docker.conf
echo ROUNDCUBE_DB_PASSWORD=$(openssl rand -base64 30) >> iredmail-docker.conf
echo IREDAPD_DB_PASSWORD=$(openssl rand -base64 30) >> iredmail-docker.conf
echo IREDADMIN_DB_PASSWORD=$(openssl rand -base64 30) >> iredmail-docker.conf
echo FAIL2BAN_DB_PASSWORD=$(openssl rand -base64 30) >> iredmail-docker.conf
echo SA_BAYES_DB_PASSWORD=$(openssl rand -base64 30) >> iredmail-docker.conf
echo USE_SOGO=YES >> iredmail-docker.conf
echo SOGO_WORKERS=5 >> iredmail-docker.conf
# ----------------------------------------------------------------------------------------
# ----------------------------------------------------------------------------------------
#
# ----------------------------------------------------------------------------------------
# Docker commit shell turns the run instance into a real docker container
#
#  	This creates a parallel process which will create the  iredmail container 
#  	as permanent docker container called iredmail 
#
#   System waits 10 minutes before creating   
#
rm -rf docker_container_create.sh
echo '#!/bin/sh' >docker_container_create.sh
echo sleep 600  >> docker_container_create.sh
echo  docker commit iredmail iredmail/mariadb:stable >> docker_container_create.sh
echo  docker stop iredmail >> docker_container_create.sh
echo  sleep 5 >> docker_container_create.sh
echo  docker start iredmail >> docker_container_create.sh
#
chmod 755 ./docker_container_create.sh
nohup  /srv/iredmail/docker_container_create.sh >/dev/null 2>&1 &
# ----------------------------------------------------------------------------------------
rm -rf ./docker_cm.sh
touch ./docker_cm.sh
chmod 755 ./docker_cm.sh
echo 'docker run --privileged -ti\' >> docker_cm.sh
echo '   --name iredmail\' >> docker_cm.sh
echo '   --env-file /srv/iredmail/iredmail-docker.conf\' >> docker_cm.sh
echo '   -p '$server_ip_add':80:80 -p '$server_ip_add':443:443 -p '$server_ip_add':995:995 -p '$server_ip_add':993:993 -p '$server_ip_add':465:465 -p '$server_ip_add':587:587 -p '$server_ip_add':25:25\' >> docker_cm.sh
echo '   --add-host mail.'$server_hostname':127.0.0.1\' >> docker_cm.sh
echo '   --add-host mail:127.0.0.1\' >> docker_cm.sh
echo '   -h '$server_hostname' --ip '$server_ip_add'\' >> docker_cm.sh
echo '   -e '$mysql_root_pwd_full'\' >> docker_cm.sh
echo '   --dns='$DNS_Server_1_full'\' >> docker_cm.sh
echo '   --dns='$DNS_Server_2_full'\' >> docker_cm.sh
echo '   -e '$Time_zone_full'\' >> docker_cm.sh
echo '   -e '$Post_pwd_full'\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/backup-mysql:/var/vmail/backup/mysql\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/mailboxes:/var/vmail/vmail1\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/mlmmj:/var/vmail/mlmmj\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/mlmmj-archive:/var/vmail/mlmmj-archive\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/imapsieve_copy:/var/vmail/imapsieve_copy\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/custom:/opt/iredmail/custom\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/ssl:/opt/iredmail/ssl\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/mysql:/var/lib/mysql\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/clamav:/var/lib/clamav\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/sa_rules:/var/lib/spamassassin\' >> docker_cm.sh
echo '   -v /srv/iredmail/data/postfix_queue:/var/spool/postfix\' >> docker_cm.sh
echo '   iredmail/mariadb:stable' >> docker_cm.sh
#
# Execute the docker container instance creation shell 
#	
/srv/iredmail/docker_cm.sh



	

