1. cd utils
2. run install_server.sh
   in Scientific Linux, there're some errors, since update-rc.d doesn't exist. This command is used to add the service to the proper level. 
   The fix is to modify the /etc/init.d/redis_6379, format the text properly, like 
`
#/bin/sh
#Configurations injected by install_server below...
#chkconfig: 345 99 10

EXEC=/usr/local/bin/redis-server
CLIEXEC=/usr/local/bin/redis-cli
PIDFILE=/var/run/redis_6379.pid
CONF=/etc/redis/6379.conf
REDISPORT=6379

case "" in
    start)
        if [ -f $PIDFILE ]
        then
                echo "$PIDFILE exists, process is already running or crashed"
        else
                echo "Starting Redis server..."
                $EXEC $CONF
'
3. If update-rc.d doesn't exist, then will use chkconfig to add a service
   add #chkconfig: 345 99 10 to /etc/init.d/redis_6379
   run chkconfig --add redis_6379
   run chkconfig redis_6379 on
   restart the server, the service should run automatically
4. Setup firewall in Scientific Linux:
   a. Menu-> System-> Firewall
   b. Other ports: 6379 and tcp
   c. Apply and Yes (the No is the default)
   