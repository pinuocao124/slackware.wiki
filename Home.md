Welcome to the slackware wiki!\b
20170615\b
a=`ifconfig eth0 | grep "inet addr" | awk '{ print $2}'`
echo $a
