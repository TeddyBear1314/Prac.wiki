Bash同时支持普通数组和关联数组。普通数组使用整数作为索引，而关联数组使用字符串作为索引


打印某个数组的元素:
echo ${array_var[0]}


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

shell数组的第一种写法：
arr=(1 5 10 50 100)

for num in ${arr[@]}; do