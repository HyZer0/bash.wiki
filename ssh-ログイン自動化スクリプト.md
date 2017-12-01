
| コマンド | 説明 |
----|---- 
| set timeout | タイムアウトする秒数を指定 |
| expect | マシンからの応答を読み取り、パターンマッチ |
| spawn | expect内でプロセスを生成するコマンド | 
| send | マシンに文字列を返答するコマンド | 
| exit | expectの処理を終了させ、返り値として指定した数字を返す | 
| interact | プロセスの制御をユーザーに渡し、ユーザーからの標準入力を受付可能にする |

#!/bin/bash<br>
<br>
USER="\<Use Name\>"<br>
HOST="\<Host Name\>"<br>
PASSWORD="\<Password\>"<br>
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
