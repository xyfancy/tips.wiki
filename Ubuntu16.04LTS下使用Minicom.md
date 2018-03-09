**1.安装Minicom**

`sudo apt-get install minicom `

**2.查看端口号**

`dmesg`

找到对应的USB挂载目录

> [  393.260470] usb 2-1.3: FTDI USB Serial Device converter now attached to ttyUSB1

**3.配置Minicom**

`sudo minicom -s`进入Serial port setup，修改Serial Device为`/dev/ttyUSB1`，然后Save setup as dfl，最后exit。

**4.启动minicom**

`sudo minicom`

退出先Crtl+A,然后Z，最后Q。如果显示设备被锁住，先输入`ls /var/lock`查看，然后`kill 0`。