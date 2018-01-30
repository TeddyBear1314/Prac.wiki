$# 是传给脚本的参数个数
$0 是脚本本身的名字
$1 是传递给该shell脚本的第一个参数
$@ 是传给脚本的所有参数的列表
$* 是以一个单字符串显示所有向脚本传递的参数，与位置变量不同，参数可超过9个
$$ 是脚本运行的当前进程ID号
$? 是显示最后命令的退出状态，0表示没有错误，其他表示有错误

bash -x:实现shell脚本逐条语句的跟踪

可以给软件包建立符号链接，这样下次更新只要改链接：
ln -s apache-maven-3.0 apache-maven
升级时只需要平行的创建一个新版本的目录：
rm apache-maven
ln-s apache-maven-3.1 apache-maven

可以将工作目录设置成环境变量，这样切换方便一点：
mkdir huangzhi

cd huangzhi
export DEMO_HOME=$(pwd)



删除一个文件内容: cat /dev/null > a.txt



shell脚本没有当前目录这个概念，要么使用~的相对目录，要不然使用绝对目录
                                                                                                                                                                      

使用env可以查看与当前终端进程相关的环境变量

cat /proc/$PID/environ可以查看这个进程的环境变量，但是太多


给shell变量赋值时如果不含空格可以不加单引号或双引号，否则需要加上

var = value:相等操作  var=value:赋值操作

环境变量是在当前进程中未定义，从父进程集成而来的变量

export命令设置环境变量，从当前shell脚本执行的任何程序都会继承这个变量

PATH是标准环境变量


获取变量的长度:
length=${#var}


可以单独将stderr重定向到一个文件，将stdout重定向到另一个文件
cmd 2>stderr.txt 1>stdout.txt
将stdout和stderr重定向到一个文件:
cmd 2>&1 output.txt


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

alias的作用是暂时的，关闭终端就失效了，所以可以将alias写入~/.bashrc防止丢失

\command是强制执行原来的命令，并忽略别名

多行注释：
:<<!
....
!