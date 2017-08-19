## Welcome to the LevelSignPlus wiki!

> 本插件的目的是增加服务器的可玩性，为服务器创造一个玩家等级系统。每个等级的玩家有不同的权限和昵称以及其他的不同属性

### 已完成如下功能:
1. 和Essentials独立的聊天前缀(不会覆盖essentials的聊天前缀)。
2. 右键牌子购买经验点数。
3. 牌子显示的数据对每个玩家都是不一样的（谁看牌子显示谁的数据)。
4. 每个等级的江湖声望会有聊天前缀，最大血量，最大领地大小，最大领地数量的不同。
5. 每个等级的玩家会有不同的基础攻击力加成。
6. 玩家击杀怪物的数量统计，以及击杀怪物排行榜。

### 教程
#### 配置文件
1. 配置文件中的等级个数可以是任意个
2. 等级节点的名字应该是: level_从0开始的连续数字，插件自己生成的配置文件相信大家一看就明白了
3. 把插件放入plugins文件夹，重启服务器。
4. 本插件依赖ProtocolLib-4.0.2和Residence-4.7.1.2
5. 领地插件配置需要：圈地的最大范围和能拥有的最大领地数量>=最大等级的最大领地范围和领地数量。领地插件的配置文件groups.yml(以版本4.1.4.4为例)MaxResidences属性要大于最大等级的领地数量上限，MaxEastWest和MaxNorthSouth这两个属性要大于最大等级的领地大小上限。
![](http://7vzpfd.com1.z0.glb.clouddn.com/3846201E-DF60-4E8D-B081-B01352CC1FC0.png)

#### 编辑木牌
牌子是该插件的重要部分，分为两种牌子：购买经验的牌子，杀怪排行榜的牌子

**1. 购买经验的牌子**

[LEVEL] －`表示观察牌子的玩家目前的Level等级`

[MAXPOINT] －`表示观察牌子的玩家升级所需经验`

[POINT] - `表示观察牌子的玩家目前的等级经验`

[NAME] - `观察牌子的玩家的名字`

![购买经验木牌](http://7vzpfd.com1.z0.glb.clouddn.com/20DAD27B-7401-4606-9E94-ECFC32D82887.png)

**2. 刷怪排行榜的牌子**

[ONE],[TWO],[THREE] - `分别代表，刷怪第一名的玩家，刷怪第二名的玩家，刷怪第三名的玩家`

[COUNT1],[COUNT2],[COUNT3] - `分别代表第一名到第三名玩家刷怪数量`

![刷怪木牌](http://7vzpfd.com1.z0.glb.clouddn.com/821C9704-0004-4CFA-96B7-4E364E0541E7.png)

#### 权限
插件没有权限，升级牌子只能op创建。关键指令也只能op执行。

#### 截图
![](http://7vzpfd.com1.z0.glb.clouddn.com/ezgif-2-3ed0487486.jpg)

![](http://7vzpfd.com1.z0.glb.clouddn.com/ezgif-2-eabda62db3.jpg)

![](http://7vzpfd.com1.z0.glb.clouddn.com/ezgif-2-fcbc6f28d8.jpg)