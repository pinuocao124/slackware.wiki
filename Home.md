Welcome to the slackware wiki! <\b>

20170615
a=`ifconfig eth0 | grep "inet addr" | awk '{ print $2}'`
echo $a
