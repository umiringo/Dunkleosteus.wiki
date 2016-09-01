#####"Begin" to "Choose Level" to "Play Game"  to "Next"  to "End"
Begin: MainMenuState -> 点击开始游戏 -> _fsm.PerformTransition(StateTransition.PressStart);

Choose Level: LevelSelectState -> 点击关卡 -> _fsm.PerformTransition(StateTransition.ChoseLevel);

Play Game: 