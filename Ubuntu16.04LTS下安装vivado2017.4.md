**1.下载vivado开发套件安装包**

下载地址：https://china.xilinx.com/support/download/index.html/content/xilinx/zh/downloadNav/vivado-design-tools.html

选择` Vivado HLx 2017.4: All OS installer Single-File Download`。

**2.解压并安装**

* 创建目录`mkdir ~/vivado`

* 使用`tar -zxvf Xilinx_Vivado_SDK_2017.4_1216_1.tar.gz -C ~/vivado`解压到创建的目录

* 使用`cd ~/vivado/Xilinx_Vivado_SDK_2017.4_1216_1`切换到解压后目录

* 使用`sudo ./xsetup`进行安装，安装目录选择/opt/Xilinx

**3.创建脚本运行**

在~/vivado目录下使用`touch run_vivado.sh`，编辑run_vivado.sh，输入以下代码：

    source /opt/Xilinx/Vivado/2017.4/settings64.sh  

    cd ~/vivado
 
    vivado

**4.将vivado路径输出**

在~/.zshrc中添加一下语句

    source /opt/Xilinx/Vivado/2017.4/settings64.sh

    export PATH=/opt/Xilinx/Vivado/2017.4/bin:$PATH



    




