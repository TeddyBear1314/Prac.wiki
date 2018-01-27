安装:
mvn clean install -Dcheckstyle.skip -Dlicense.skip -Dexec.skip=true -Dfindbugs.skip -Dmaven.test.skip -Dmaven.javadoc.skip

挂载ramdisk：
mkdir /mnt/ramdisk"
sudo mount -t ramfs -o size=1gb ramfs /mnt/ramdisk"
sudo chmod a+w /mnt/ramdisk"
mount -t ramfs"