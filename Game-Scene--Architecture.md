Architecture Graphic：

![Game scene Architecture](http://imglf.nosdn.127.net/img/NmVvRlJJNlJqVkg3VGREUG5qZHB4eE5Rb2k4bzZGZVpQT2t6d1VlUFBxY01WSWFhdGk0TENBPT0.png)

#LevelPlayMgr
用于负责所有的游戏逻辑，不同的关卡的区别在于所挂载的GameContainer。
提供的逻辑包括
* 1.添加和删除线条
* 2.成功和失败控制（目前没有失败）
* 3.Star的状态迁移

本身的状态迁移为
开始->成功->详情
单线切换，无需状态机

