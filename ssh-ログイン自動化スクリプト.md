#!/bin/bash<br>
<br>
USER="<Use Name>"<br>
HOST="<Host Name>"<br>
PASSWORD="<Password>"<br>
<br>
echo 'Connecting...'<br>
<br>
expect -c "<br>
set timeout 5<br>
spawn ssh ${USER}@${HOST}<br>
expect \"password:\"<br>
send \"${PASSWORD}\n\"<br>
interact<br>
"