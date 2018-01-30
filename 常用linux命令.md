查看机器上有几个CPU:
cat /proc/cpuinfo |grep "physical id"|sort|uniq|wc -l


查看总共有多少个逻辑核：
cat /proc/cpuinfo | grep "processor" | wc -l

find命令：

同时读取stdin和文件内容:
echo "Text through stdin"|cat - debugx.sh

find <PATH> -name 通配符
find <PATH> -iname 通配符(忽略大小写)

使用OR:
find . \(-name "*.txt" -o -name "*.pdf" \)

find <PATH> -path 通配符：返回的是绝对路径

find . -regex ".*\(\.py|\.sh\)$":使用正则表达式匹配

find . ! -name *.txt:找不以.txt结尾的文件

find . -maxdepth 1 -type f :找到深度为1的普通文件

.[Jj][Pp][Gg]使这项匹配不区分大小写