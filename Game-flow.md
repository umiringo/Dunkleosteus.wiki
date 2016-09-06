#####"Begin" to "Choose Level" to "Play Game"  to "Next"  to "End"
Begin: MainMenuState -> 点击开始游戏 -> LevelSelectState

Choose Level: LevelSelectState -> 点击关卡 -> GameSceneState

Play Game: GameSceneState -> 返回 -> LevelSelectState
                          
           GameSceneState -> 继续 -> GameSceneState（下一关）
