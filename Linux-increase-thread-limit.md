You can check nproc by running following command

ulimit -u

and to change it

sudo vim /etc/security/limits.conf

and add following line with appropriate values.

{user_name} hard nproc {value}


possible solution:
vi /etc/security/limits.d/90-nproc.conf
# Default limit for number of user's processes to prevent
# accidental fork bombs.
# See rhbz #432903 for reasoning.

*          soft    nproc     1024
root       soft    nproc     unlimited


