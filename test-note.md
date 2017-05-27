常用adb命令：
（1）获取apk包名：
aapt dump badging renren.apk
（2）监控应用的内存和CPU命令：
adb shell top -d 1 | grep com.renren.mobile.android > D:\neicun.txt
（3）录制脚本导出：（这里导出的是使用café工具后录制的脚本）
adb pull /data/data/com.renren.mobile.android/files D:\record_data
（4）查看手机是否连接：
adb devices
（5）安装和卸载应用：
	adb install rr.apk
	adb uninstall rr.apk
（6）保存log：
adb logcat *:W -f >>D:\log.txt
（7）获取单个应用的流量：
A : 进去命令行-------adb shell
B：获取应用的进程号------top
C：查看流量文件-----cd proc/uid_stat/对应uid的编号 （eg: u0_a145 对应 10145）
cat tcp_rcv  下行流量
cat tcp_snd 上行流量
（8）获取手机总体流量消耗：（VOIP语音的方法）
adb pull /proc/self/net/dev   D:\record_data0722\1.txt
adb pull /proc/self/net/dev   D:\record_data0722\2.txt
（9）查看设备中所有的包，在CMD窗口中执行以下命令：
adb shell
cd data/data
ls
（10）其他
android list targets               显示系统中全部android平台
adb shell am start -n包名/包名＋类名（-n类名,-a action,-d date,-m MIME-TYPE,-c category,-e扩展数据,等）。           启动activity
adb bugreport             查看bug报告
adb get-serialno           获取设备序列号