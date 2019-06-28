# adb shell commd
* adb shell dumpsys activity top
> 可以查看当前应用的包名信息、activity名称、View结构信息
* adb shell dumpsys
> 帮当前所用运行的应用的四大组件信息全部打印出来。adb shell dumpsys > info.txt

* adb shell dumpsys [package name]
> 查看包名信息 相当于AndroidManifest.xml中的内容
* adb shell dumpsys meninfo [pname/pid]
> 查看指定进程名或进程id的内存信息
* adb forward
> 设备的端口转发 adb forward tcp:23946 tcp:23946
IDA 调试中非常有用
* adb jdwp 
> 查看可以调试的应用进程号
* adb logcat
> adb logcat -s tag  