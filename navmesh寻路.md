基于unity的navmesh寻路，用于将unity中的三角网格行走层数据导入服务器中，用于服务器进行怪物的AI、玩家寻路、技能战斗等判断。寻路方式采用A*算法。服务器算法参考game-ai项目，客户端操作参考[Unity NavMesh数据导出演示客户端](https://github.com/jzyong/NavMeshDemo)

# 客户端导出navmesh数据操作
1. 将地图取名为map101，创建行走层对象xingzouceng，添加Mesh Renderer，Mesh Filter，Mesh Collider组件
2. 烘培行走层对象
3. 点击测试地图大小，修改地图范围
4. 点击生成巡逻数据<br>
![操作窗口](https://raw.githubusercontent.com/jzyong/game-server/master/game-config/src/main/resources/image/navmesh-window.png)
![客户端地图](https://github.com/jzyong/game-server/blob/master/game-config/src/main/resources/image/map101-client.png)

# 服务器寻路操作
1. 在unity客户端工程中将生成的101.navmesh数据复制到工程目录中，运行服务器检测客户端
![服务器寻路](https://raw.githubusercontent.com/jzyong/game-server/master/game-config/src/main/resources/image/map101-server.png)

# 寻路方式

## 多边形寻路
多边形寻路参考`PolygonNavMesh` 原理：<br>
1. 将unity导出的数据生成凸多边形
2. 找出所有凸多边形共享的边
3. 使用A*算法找出起点到目标点所经过的多边形列表
4. 使用漏斗算法找出顶点坐标

unity寻路网格导出脚本[PolygonNavMeshWindow](https://github.com/jzyong/game-server/blob/master/game-ai/src/test/resources/navmesh/PolygonNavMeshWindow.cs)

## 三角形寻路
三角形寻路参考`TriangleNavMesh` 原理同多边形
## 顶点寻路
顶点寻路参考`NodeNavMesh` 直接A*搜索顶点坐标

## 总结
1. 多边形寻路和三角形寻路由于原理相同，性能消耗差不多，由于多边形合并了三角形，速度稍微快一些；顶点寻路相比于多边形寻路慢了5~40倍
2. 多边形寻路需要导出的寻路数据在行走层中没有额外的顶点，共边顶点坐标需要一致，顶点寻路由于由于采用阻挡区三角形顶点寻路，因此没有此限制，但是增加了额外的阻挡区数据
3. 多边形寻路支持3D寻路，顶点寻路只能平面寻路
