# Linux交流分享

**1.用Android Grok查找代码**

http://192.168.0.33:8080/source/

**2.如何查找文件**

find ./ -name build.prop

解释:find +路径＋参数（name）＋文件名

find -iname build.prop

**3.切换到root用户**

sudo su

**４.如何查屏幕分辨率**

第１步：切换成root用户

sudo su

第２步：进入sys目录

cd /sys

第３步：查找显示器的相关信息

find . -name "*display*“

第４步：查找字符串"physical dimensions"

grep -rn "physical dimensions"  ./kernel/debug/dri/0/i915_display_info

得到结果：

physical dimensions: 340x190mm


**5.如何使用命令行进行计算**

python，回车

再输入数字，进行各种计算