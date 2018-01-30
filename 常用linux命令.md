查看机器上有几个CPU:
cat /proc/cpuinfo |grep "physical id"|sort|uniq|wc -l


查看总共有多少个逻辑核：
cat /proc/cpuinfo | grep "processor" | wc -l