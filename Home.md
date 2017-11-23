一个基于棋牌、MMO游戏的分布式java游戏服务器，理论上可以无限水平扩展网关服，大厅服、游戏服达到人数承载。每个以scripts名字结尾的目录都为相应项目的脚本文件。  

![服务器架构图](https://raw.githubusercontent.com/jzyong/game-server/master/game-config/src/main/resources/image/server-architecture.jpg)


## 项目介绍

* [相关技术](https://github.com/jzyong/game-server/wiki/%E7%9B%B8%E5%85%B3%E6%8A%80%E6%9C%AF)
* [架构原理简介](https://github.com/jzyong/game-server/wiki/%E6%9E%B6%E6%9E%84%E5%8E%9F%E7%90%86%E7%AE%80%E4%BB%8B)
* [部署流程](https://github.com/jzyong/game-server/wiki/%E9%83%A8%E7%BD%B2%E6%B5%81%E7%A8%8B)

## 组件模块

* [核心包 game-engine](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)
    * [Java脚本](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)
    * [线程模型](https://github.com/jzyong/game-server/wiki/%E6%9E%B6%E6%9E%84%E5%8E%9F%E7%90%86%E7%AE%80%E4%BB%8B)
* [公共代码 game-model](https://github.com/jzyong/game-server/wiki/%E6%9E%B6%E6%9E%84%E5%8E%9F%E7%90%86%E7%AE%80%E4%BB%8B)
* [游戏AI game-AI](https://github.com/jzyong/game-server/wiki/%E6%9E%B6%E6%9E%84%E5%8E%9F%E7%90%86%E7%AE%80%E4%BB%8B)
    * [navmesh寻路](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)
    * [行为树](https://github.com/jzyong/game-server/wiki/%E6%9E%B6%E6%9E%84%E5%8E%9F%E7%90%86%E7%AE%80%E4%BB%8B)
* [游戏配置 game-config](https://github.com/jzyong/game-server/wiki/%E6%9E%B6%E6%9E%84%E5%8E%9F%E7%90%86%E7%AE%80%E4%BB%8B)
* [通信消息 game-message](https://github.com/jzyong/game-server/wiki/%E6%9E%B6%E6%9E%84%E5%8E%9F%E7%90%86%E7%AE%80%E4%BB%8B)
* [工具 game-tool](https://github.com/jzyong/game-server/wiki/%E5%B7%A5%E5%85%B7%E9%A1%B9%E7%9B%AE-game-tool)
* [游戏插件 game-maven-plugin](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)

## 通用服务器

* [注册中心 game-cluster](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)
* [网关服 game-gate](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)
* [大厅服 game-hall](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)
* [日志服 game-log](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)
* [充值服 game-billing](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)
* [服务器监控服 game-manage](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)

## 游戏服务器

* [捕鱼游戏服 game-bydr](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)
* [捕鱼世界服 game-bydr-world](https://github.com/jzyong/game-server/wiki/%E6%95%AC%E8%AF%B7%E6%9C%9F%E5%BE%85)

