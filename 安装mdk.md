 1.首先下载mdk

    开源方式github（如何使用github，自行baidu）

    开源地址：git://github.com/huoyu820125/Micro-Development-Kit.git


2.将下载后的项目，保存到希望的安装目录下

    比如期望安装到“E:\第三方库\Micro-Development-Kit”，那么E:\第三方库\Micro-Development-Kit目录下应该有

    4个文件夹include、source、mdk_static、example

3.编译引擎

    3.2linux下，进入mdk_static直接make，生成mdk.a静态库在“安装目录/lib”下
    3.2windosw

        3.2.1打开mdk_static/mdk.dsp

        3.2.2将mdk头文件目录（本例中是“E:\第三方库\Micro-Development-Kit\include”），设置到设置VC的include目录下

        3.2.3直接编译，生成mdk.lib(release版本)和mdk_d.lib(debug版本)在“安装目录/lib”
4.编译完成，即安装完成


5.编译example验证安装结果

    5.1linux:

         修改makefile中mdk安装目录，如图位置，改成你的linux下的mdk安装目录

        直接make编译，不报错即正常

    5.2windows:

        打开\example\main.dsp

        将mdk的lib目录（本例中是“E:\第三方库\Micro-Development-Kit\lib”）加入到VC的lib目录中如图

        直接编译，不报错，即正常 