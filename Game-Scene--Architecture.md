#Architecture Graphic：

![Game scene Architecture](http://imglf.nosdn.127.net/img/NmVvRlJJNlJqVkg3VGREUG5qZHB4eE5Rb2k4bzZGZVpQT2t6d1VlUFBxY01WSWFhdGk0TENBPT0.png)

###LevelPlayMgr
用于负责所有的游戏逻辑，不同的关卡的区别在于所挂载的GameContainer。
提供的逻辑包括
* 添加和删除线条
* 成功和失败控制（目前没有失败）
* Star的状态迁移

产生的逻辑结果为游戏结束（胜利）
调用到GameContainer.cs的逻辑

###GameContainer
游戏本体的演出部分。接口为LevelPlayMgr调用。
```DoWin -> 进入胜利演出

```胜利演出+点击 -> 进入细节展示

```显示选单

