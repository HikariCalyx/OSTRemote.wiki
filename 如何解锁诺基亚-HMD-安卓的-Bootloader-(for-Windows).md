本教程是原本发表在 HikariCalyx.com 的更新版本。
如果您是 macOS / Linux 用户，请参考旧版教程（英文）：https://hikaricalyx.com/2018/05/30/guide-how-to-unlock-bootloader-qualcomm-t3769930/

您拿到解锁码文件之后，请前往本 repo 的 releases 栏目下载解锁工具：
https://github.com/HikariCalyx/OSTRemote/releases/tag/1.0.0.u.milestone4

其中，hmd_qualcomm_unlock_cn_1.0.0.m4.exe 是中文版本。

我们假设您已经安装好了相关驱动，若未安装，请去下载安装 NOST：
https://github.com/StollD/NOST/releases

![](http://fihfirmwarecn.applinzi.com/newunlock/A001.png)

请打开 hmd_qualcomm_unlock_cn_1.0.0.m4.exe，![](http://fihfirmwarecn.applinzi.com/newunlock/它的源代码请看这里.png)(https://github.com/HikariCalyx/OSTRemote/blob/master/FlashingScript/qualcomm_unlock_script_cn.bat)
由于使用了 Bat2Exe ，可能会被视作木马程序，请将其放行。

阅读完使用说明之后，请按任意键继续，并将手机关机连接电脑。
此时手机应当会被自动置入 Download mode。
一定几率下，会遇到手机直接出现关机充电动画，请保持手机连接状态的时候按住手机的音量减号和电源键开机。

![](http://fihfirmwarecn.applinzi.com/newunlock/A002.png)

如果手机进入 Download mode 之后，出现了如下图所示的界面，则表示电脑已经识别到手机。
如果没有，请检查是否正确安装驱动，尾插是否遇到松动问题。
必要的话建议联系售后更换尾插之后再来操作。

![](http://fihfirmwarecn.applinzi.com/newunlock/A003.png)

以解锁 Bootloader 的情况来讲，请输入 1，然后按回车键继续。
出现如下所示的提示之后，请将解锁码文件放置在和该解锁脚本同一目录下。
允许使用 [您手机的 SN 码].bin 或 unlock.bin 或 unlock.key 三种文件名。
最终被选到的解锁码文件以这三个中最靠前的为准，然后按任意键继续。

![](http://fihfirmwarecn.applinzi.com/newunlock/A004.png)

识别到解锁码文件之后，如果您确定要解锁，请输入小写 yes 后按回车键确认解锁。

![](http://fihfirmwarecn.applinzi.com/newunlock/A005.png)

如果您使用的是 Nokia 2、5 或 6，仅需等待工具告诉您解锁成功即可。

如果您使用的不是 Nokia 2、5 或 6，接下来工具会要求您查看手机屏幕的提示。
在手机上操作完成之后，您应立即回到电脑前按任意键继续操作，并等待下一次提示。

![](http://fihfirmwarecn.applinzi.com/newunlock/A006.png)

![](http://fihfirmwarecn.applinzi.com/newunlock/A007.png)

如果解锁遇到问题，工具会告诉您原因。
对于夏普手机，如果并非遇到下图给出的错误提示，则说明您的电脑和夏普的驱动不太兼容，请尝试更换另一台电脑或使用虚拟机再来尝试解锁。

![](http://fihfirmwarecn.applinzi.com/newunlock/A008.png)

如果您需要更换槽位，回到主菜单后，请输入 2 后回车。

![](http://fihfirmwarecn.applinzi.com/newunlock/A009.png)

如果出现的 current-slot 是 A，您应当输入 b 后回车，工具将会把槽位切换到 B 后重新进入 Download mode，这个时候您再尝试回到主菜单重新解锁。
在 Nokia 2、5 或 6 上，此功能无效。

总的来讲，这比先前的解锁方案应当是简单多了。