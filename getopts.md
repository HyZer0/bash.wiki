# エラーを非表示
# ":"は引数有り無しを判断している
getopts n:u: OPT 2> /dev/null
    case $OPT in
        n) echo '${1}'=${1}
           echo '${2}'=${2}
           echo "$OPTARG";;
        u) echo '${1}'=${1}
           echo '${2}'=${2}
           echo "$OPTARG";;
        *) echo "Error Code:400"
           echo "Option Not Found.";;
    esac