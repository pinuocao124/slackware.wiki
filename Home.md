Welcome to the slackware wiki!<br>
20170615<br>
a=`ifconfig eth0 | grep "inet addr" | awk '{ print $2}'`
echo $a
