$# 是传给脚本的参数个数
$0 是脚本本身的名字
$1 是传递给该shell脚本的第一个参数
$2 是传递给该shell脚本的第二个参数
$@ 是传给脚本的所有参数的列表
$* 是以一个单字符串显示所有向脚本传递的参数，与位置变量不同，参数可超过9个
$$ 是脚本运行的当前进程ID号
$? 是显示最后命令的退出状态，0表示没有错误，其他表示有错误

bash -x:实现shell脚本逐条语句的跟踪

可以给软件包建立符号链接，这样下次更新只要改链接：
ln-s apache-maven-3.0 apache-maven
升级时只需要平行的创建一个新版本的目录：
rm apache-maven
ln-s apache-maven-3.1 apache-maven

可以将工作目录设置成环境变量，这样切换方便一点：
mkdir huangzhi
cd huangzhi
export DEMO_HOME=$(pwd)

环境变量启动就加入可以添加到~/.bahsrc

cd -可以进入上一次的目录，看来-用来切换目录很方便

删除一个文件内容: cat /dev/null > a.txt



shell脚本没有当前目录这个概念，要么使用~的相对目录，要不然使用绝对目录

当使用.sh脚本的时候，千万不能有windows换行符

使用env可以查看与当前终端进程相关的环境变量

cat /proc/$PID/environ可以查看这个进程的环境变量，但是太多

cat printf.sh |tr "\n" "\t":将输出流中的换行符全部换成制表符

给shell变量赋值时如果不含空格可以不加单引号或双引号，否则需要加上

var = value:相等操作  var=value:赋值操作

环境变量是在当前进程中未定义，从父进程集成而来的变量

export命令设置环境变量，从当前shell脚本执行的任何程序都会继承这个变量

PATH是标准环境变量

export PATH="$PATH:/home/user/bin"

获取变量的长度:
length=${#var}
使用let进行计算:
no1=4
no2=5
let result=no1+no2
let result++
let result+=6
let result-=6

退出状态可以通过$?获得
可以单独将stderr重定向到一个文件，将stdout重定向到另一个文件
cmd 2>stderr.txt 1>stdout.txt
将stdout和stderr重定向到一个文件:
cmd 2>&1 output.txt
或者
cmd &> output.txt

tee将stdout的一份副本写入文件，将另一份副本作为后续命令的stdin:
cat a* | tee out.txt |cat -n

cat -n可以在前面加行号输出

将脚本直到EOF前的内容输出到log.txt
#! /bin/bash
cat <<EOF>log.txt
LOG FILE HEADER
This is a test file log
Function: System statistics
EOF

文件打开模式:
只读模式
截断模式
追加模式

<操作符用于从文件中读取至stdin。>操作符用于截断模式的文件写入(数据在目标文件中被截断时候写入)。
>>操作符用于追加模式的文件写入(数据被添加到现有内容之后)

exec 3< input.txt #使用file descriptor 3打开读取文件
下面可以使用
cat <&3读取

Bash同时支持普通数组和关联数组。普通数组使用整数作为索引，而关联数组使用字符串作为索引

查看bash的版本:
bash --version

打印某个数组的元素:
echo ${array_var[0]}

alias rm='cp $@ ~/backup;rm $@'
打印数组的所有值：
echo ${array_var[*]}
或者
echo ${array_var[@]}

打印数组长度:
echo ${#array_var[*]}

关联数组使用之前需要声明:
declare -A ass_array
赋值时[]的索引不用加""
ass_array=([apple]='100dollars' [pear]='200dollars')

获取数组的所有索引:
echo ${!ass_array[*]}

使用alias避免冗长的命令:
alias install='sudo apt-get install'

alias的作用是暂时的，一旦关闭终端，就失效
将alias写在~/.bashrc可以防止丢失

\command 执行原本的命令，并忽略别名

tput setb 0~7:设置当前shell的背景色
tput setf 0~7:设置当前shell的前景色

date --date "Jan 20 2001" +%A

tput sc:储存光标位置
tput rc:恢复光标位置
tput ed:清除从光标到行尾的所有内容

bash -x xxx.sh: 启动跟踪调试shell脚本
或者sh -x: -x标志能打印出所执行的每一行命令以及当前状态，并输出到stdout。如果只关注部分命令及参数的打印输出，
可以使用set built-in来启用或禁止调试打印。

set -x:在执行时显示参数和命令
set +x:禁止调试
set -v:当命令进行读取时显示输入
set +v:禁止打印输入

把shebang从#!/bin/bash改成#!/bin/bash -xv也可以启用调试

读取命令的输出:(子shell)
cmd_output=$(ls | cat -n)

加()就是在子shell中运行，不会影响到当前shell

IFS(Internal Field Separator)是shell脚本中重要概念，
IFS是存储定界符的环境变量

for循环使用列表形式：
for i in {a..z};
while循环:(使用true就是无限循环)
while condition
do
commands;
done;

[ condition ] && action;#如果condition为真，执行action
[ condition ] || action;#如果condition为假，执行action

-eq
-ne
-gt
-lt
-ge
-le
[]内逻辑与:-a 逻辑或:-o

测试文件系统相关属性:
[ -f $file_var ]:如果给定的变量包含正常的文件路径或文件名，返回true
[ -x $var ]:如果给定的变量包含的文件可执行，返回true
[ -d $var ]:如果给定的变量包含的是目录，返回true
[ -e $var ]:如果给定的变量包含的文件存在，返回true
[ -c $var ]:给定的变量包含的是字符设备文件的路径，返回true
[ -b $var ]:给定的变量是块设备文件的路径，返回true
[ -w $var ]:包含的文件可写,返回true
[ -r $var ]:包含的文件可读， 返回true
[ -L $var ]:包含的是符号链接，返回true

字符串比较时最好用双中括号
[[ $str1 ==$str2 ]]:包含的文本是完全一样的，返回true
[[ $str1 < $str2]]:如果str1的字母序比str2小，返回true
[[ -z $str1 ]]:str1包含的是空字符串，返回true
[[ -n $str1 ]]:str包含的是非空字符串，返回true

使用&& 或者 ||将多个条件组合起来:
if [[ -n $str1 ]] && [[ -z $str2 ]]
then
commands;
fi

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

seq 100生成1~100的数字

列出当前目录下的所有目录:
ls -F|grep "/$"
或者
ls -l|grep "^d"

在多个目录之间切换:
pushd   popd  dirs


统计文件行数:
wc -l filename

统计文件单词数:
wc -w filename

使用grep对当前目录的文本进行递归搜索:
grep "text" . -R -n


查看一个进程的所有环境变量（因为默认的分割符石null，所以替换成换行符）:
cat /proc/进程ID/environ | tr '\0' '\n'

和后面的字母作区分也是${a}aa


export命令用来设置环境变量。从当前脚本执行的任何程序都会继承这个变量，在执行的应用程序或者shell脚本中到处特定的变量。
有很多标准环境变量可供shell使用
PATH是其中之一。
在给出执行的命令后，shell自动在PATH里的目录查找对应的可执行文件

PWD是标准环境变量

获得变量值的长度：
var=100000
echo ${#var}

一般if的写法是：（一定要添加then）
if [ $UID -ne 0 ]; then

无法解释,就是这么炫：
 echo "scale=2;3/8"|bc

通过上一个命令查看返回结果$?

command | tee a.txt：一方面在stdout输出，一方面输出到a.txt

使用管道的stdin作为后续命令的参数:
cmd|cmd -

输出shell数组全部元素:为什么数组输出全要${}
echo ${array_var[*]}

所以说将命令输出作为变量值有2中方法：
'commands'
或者
$(commands)

echo -n:do not output the trailing newline

[ condition ] && action;#如果condition为真，则执行action
[ condition ] || action;#如果condition为假，则执行action

等号前后木有空格是赋值语句，前后有空格是相等关系

使用 if test可以不管字符串是2个[[,而其余是1个[

将文本文件中的多个\n压缩成一个\n，这样不会出现空行
cat a.txt | tr -s '\n'

find命令可以使用-print0输出，这样文件名中有\n也没事,-name参数必须用""包起来
使用-iname可以区分大小写

find ~/huangzhi \( -name "*README.txt" -o -name "*README.md" \)


CREATE TABLE AGROUP(
GPR_NBR CHAR(10) PRIMARY KEY,

GRP_NAM VARCHAR(64) NOT NULL,

REG_DTE DATE NOT NULL,

USR_CNT INT NOT NULL
);

INSERT INTO USER (USR_NBR, STU_NAM, STU_COD, STU_AGE)

VALUES ('10000000001', '大灰狼', 'M', 26);

INSERT INTO USER (USR_NBR, STU_NAM, STU_COD, STU_AGE)

VALUES ('10000000002', '小红帽', 'F', 15);

存储分为分页式，分段式，固定分区，段页式
网络拓扑分为星形，总线形，环形往和网状
os的管理为作业管理，文件管理，存储管理和设备管理和进程管理
数据流图分为变换型和事务型
工作量最大是需求分析阶段
黑盒测试不可测试未执行的代码
瀑布模型本质是线性顺序模型
TCP/IP为应用层，传输层，网络层和链路层

（45, 80,48,40, 22, 78）的第四次简单选择和插入排序之后的结果

DES算法采用的是刘密码
DSS用于数字签名，RSA用于加密和签名
TCP面向连接，UDP面向无连接的服务
进程在执行过程中拥有独立的内存单元，是os分配资源的最小单位
线程是进程的一个实体,是CPU调度和分派的基本单位,它是比进程更小的能独立运行的基本单位.线程自己基本上不拥有系统资源,只拥有一点在运行中必不可少的资源(如程序计数器,一组寄存器和栈),但是它可与同属一个进程的其他的线程共享进程所拥有的全部资源.
一个线程可以创建和撤销另一个线程;同一个进程中的多个线程之间可以并发执行.

servlet有init，doGet和doPost方法

冒泡稳定
选择稳定
插入稳定
归并稳定
快拍不稳定
基数稳定
希尔不稳定
对不稳定

软件终止是可维护性差


组装测试是在概要设阶段

find . ! -name可以在目录和-name之间加一个！代表取反

可以指定参数-maxdepth和-mindepth


使用-exec执行时因为{}的参数是一个个给的，所以最后必须使用\;
find . -type f -user root -exec chown slynux {} \;

ls按大小排序:
ls -Sl

-maxdepth 1没有等号
有时候需要使用-print才有正确结果

xargs将stdin转换为命令行参数,还可以单行文本变多行，或者多行变单行
单行使用管道进行连接的命令更高效
xargs紧跟在管道操作符之后,作用类似find命令的-exec参数

总之cat a.txt|xargs也可以将多行文本变为单行

一群不变参数中有一个可变参数在文本文件里：
cat args.txt | xargs -I {} ./cecho.sh -p {} -l

cat files.txt | xargs -I {} cat {}
等价于
cat files.txt |{whle read arg; do cat $arg; done}
|args还可以将多个空格变为一个
等价于
| tr -s ' '

输入文件不能直接作为输出文件

sort -n a.txt:按数字进行排序

将两个文件简单合并到第三个文件：
sort -m a.txt b.txt > c.txt

sed删除空行:
sed '/^$/d'

环境变量$RANDOM总是返回一个随机数

$$会被替换成当前脚本进程的ID

为什么dd可以测试内存的速度

2>之间不加空格表示重定向fd 2

grep是从文本中逐行比较的，可以使用^或$表示只从开头或结尾表示

通过管道直接将echo的结果传给interative.sh也是可行的，
使用 < input.data也可以作为interactive.sh的数据

使用的命令终端就是与设备文件相关联的，写入对应的设备文件，就是写入终端
不同形态的文件：目录，普通文件，块设备，字符设备，符号链接，套接字和命名管道

seek is to advance the stream of Key-Value pairs to a certain point in the iteration

idea快捷键:
召唤terminal：
alt + F12

ssh user@host "COMMAND1;COMMAND2;COMMAND3"：在远程主机上执行，并把结果写在当前主机的shell中

echo "COMMANDS" | ssh user@remote_host > stdout.txt 2> stderr.txt

ssh mac@192.168.0.1 "echo user: ${whoami}; echo OS: ${uname}"

写成一般化的形式:
COMMANDS="command1;command2;command3"
ssh user@hostname "$COMMANDS"


将数据重定向至远程shell的stdin:
echo "text" | ssh user@remote_host 'cat >> list'

将文件中的数据重定向:
ssh user@remote_host 'cat >> list' < file

列出系统的开放端口及运行在端口上的服务:
lsof -i

列出本地主机当前的开放端口和服务:
netstat -tnp

统计当前目录比较大的文件
 du -ak /home/experiment/huangzhi/ | sort -nrk 1 |head

find /home/experiment/huangzhi/ -type f -exec du -m {} \;|sort -nrk 1|head

/usr/bin/time:这个time命令包含的选项更多

ps -eo comm,pcpu:其中comm表示命令名， pcpu表示cpu使用率

$$:表示当前脚本的进程ID


在/var/log中创建并写入日志是由被称作syslog的协议处理的，由daemon process syslogd负责执行，标准应用进程可以使用syslog记录日志信息
使用命令logger通过syslogd记录日志

shell去除变量最后面的%:
pusg=${pusg/\%/}

ps -ef显示所有进程的信息

列出占用cpu最多的10个进程:
ps -eo comm,pcpu --sort -pcpu | head

ps -C java -o pid=
可以移除头部的PID
=
pgrep java


伴随ps条目列出环境变量:
ps -eo cmd e


pkill和killall的区别？

线程在sleep状态下可以响应中断信号
which java找出的是当前用户的java命令所在位置
whereis java找出的是所有java命令的位置

file 文件的绝对路径:可以看到文件的类型信息
whatis java:会出现java命令简短的描述信息

cat /proc/cpuinfo | head -n 5 | tail -n 1
:获取cpu名称
获取内存大小:
cat /proc/meminfo |head -1
列出所有的硬件信息:
lshw

/proc： an in-memory pseudo filesystem
提供一个从user space读取系统参数的接口

ls /proc/process-ID/fd可以查看所有的文件描述符

bash -x 原来执行的命令
:可以看中间使用的环境变量是否正确，目前来看出现奇怪的环境变量很多是因为env.sh配置错啦


uname -s == uname -a|cut -d ' ' -f1

cat > ${dst} <<EOF


函数的参数个数使用$#，第一个参数是$1，依次类推

awk '/pattern/action' filenames

难道调用函数可以是
脚本名 函数名 参数

为什么bash的赋值是=左右不能有空格?

shift是为了移除最左边的参数

使用sed去除注释行:
HOSTLIST=$(cat "${ALLUXIO_CONF_DIR}/masters" | sed  "s/#.*$//;/^$/d")


${@// /\\ }:ssh将本地参数中的空格转义成\空格

今晚改一下ppt，并且看一下mmap$slice到底出了什么问题

SERVICE_ARGS=("${SERVICE_ARGS[@]}" "$1")
:取数组的每一个参数，用空格分割，并加入$1作为参数

使用正则表达式来表达OR:
"$SERVICE" =~ ^(hiveserver2|beeline|cli)$

这样输出日期，简直比直接输出好上100倍:
echo "$(date +"%Y-%m-%d %T"): Starting HiveServer2"

还真有jaas这东西

shell数组的第一种写法：
arr=(1 5 10 50 100)

for num in ${arr[@]}; do

shell数组的第二种写法：

