###cd utils
### run install_server.sh
   in Scientific Linux, there're some errors, since update-rc.d doesn't exist. This command is used to add the service to the proper level. 
   The fix is to modify the /etc/init.d/redis_6379, format the text properly, like 

* EXEC=/usr/local/bin/redis-server
* CLIEXEC=/usr/local/bin/redis-cli
* PIDFILE=/var/run/redis_6379.pid
* CONF=/etc/redis/6379.conf
* REDISPORT=6379


### If update-rc.d doesn't exist, then will use chkconfig to add a service
   * add '#chkconfig: 345 99 10 to /etc/init.d/redis_6379'
*    run chkconfig --add redis_6379
*    run chkconfig redis_6379 on
*    restart the server, the service should run automatically
### Setup firewall in Scientific Linux:
1. Menu-> System-> Firewall
1.    Other ports: 6379 and tcp
1.    Apply and Yes (the No is the default)
   