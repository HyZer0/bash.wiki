# ":"は引数有り無しを判断している
getopts n:u: OPT 2> /dev/null<br>
    case $OPT in<br>
        n) echo '${1}'=${1}<br>
           echo '${2}'=${2}<br>
           echo "$OPTARG";;<br>
        u) echo '${1}'=${1}<br>
           echo '${2}'=${2}<br>
           echo "$OPTARG";;<br>
        *) echo "Error Code:400"<br>
           echo "Option Not Found.";;<br>
    esac<br>
exit