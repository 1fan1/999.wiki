newdoub.com
https://doub.loan/brook-jc3/

系统要求
CentOS 6+ / Debian 6+ / Ubuntu 14.04 +

推荐 Debian 7 x64，这个是我一直使用的系统，我的脚本在这个系统上面出错率最低。

脚本版本
Ver: 1.1.10

安装步骤
执行下面的代码下载并运行脚本。

wget -N --no-check-certificate https://softs.fun/Bash/brook.sh && chmod +x brook.sh && bash brook.sh
 
# 如果上面这个脚本无法下载，尝试使用备用下载：
wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/brook.sh && chmod +x brook.sh && bash brook.sh
运行脚本后会出现脚本操作菜单，选择并输入 1 就会开始安装。

点击展开 查看更多

使用说明
进入下载脚本的目录并运行脚本：

./brook.sh
然后选择你要执行的选项即可。

 Brook 一键管理脚本 [vx.x.x]
 ---- Toyo | doub.loan/brook-jc3 ----
 
 0. 升级脚本
————————————
 1. 安装 Brook
 2. 升级 Brook
 3. 卸载 Brook
————————————
 4. 启动 Brook
 5. 停止 Brook
 6. 重启 Brook
————————————
 7. 设置 账号配置
 8. 查看 账号信息
 9. 查看 日志信息
10. 查看 链接信息
————————————
 
 当前状态: 已安装 并 已启动
 
 请输入数字 [0-10]:
其他操作
启动：/etc/init.d/brook start

停止：/etc/init.d/brook stop

重启：/etc/init.d/brook restart

查看状态：/etc/init.d/brook status

安装目录：/usr/local/brook

配置文件：/usr/local/brook/brook.conf

日志文件：/usr/local/brook/brook.log（注意正常情况下，日志是不会记录使用信息的，只会记录报错）