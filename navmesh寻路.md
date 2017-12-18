基于unity的navmesh寻路，用于将unity中的三角网格行走层数据导入服务器中，用于服务器进行怪物的AI、玩家寻路、技能战斗等判断。寻路方式采用A*算法。服务器算法参考game-ai项目，客户端操作参考[Unity NavMesh数据导出演示客户端](https://github.com/jzyong/NavMeshDemo)

### 客户端导出navmesh数据
1. 将地图取名为map101，创建行走层对象xingzouceng，添加Mesh Renderer，Mesh Filter，Mesh Collider组件
2. 烘培行走层对象
3. 点击测试地图大小，修改地图范围
4. 点击生成巡逻数据<br>
![操作窗口](https://raw.githubusercontent.com/jzyong/game-server/master/game-config/src/main/resources/image/navmesh-window.png)
![客户端地图](https://github.com/jzyong/game-server/blob/master/game-config/src/main/resources/image/map101-client.png)

### 服务器寻路
1. 在unity客户端工程中将生成的101.navmesh数据复制到工程目录中，运行服务器检测客户端
![服务器寻路](https://raw.githubusercontent.com/jzyong/game-server/master/game-config/src/main/resources/image/map101-server.png)
