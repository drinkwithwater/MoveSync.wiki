这个项目简单地实现了一个网络移动的同步机制。
该机制的实现思路根据手游《王者荣耀》的移动效果反推而来（并不保证完全一样）。

思路介绍如下：

### 1)消息设计

  客户端监听用户的移动操作，把移动方向发送给服务器端。
  服务器端在每个逻辑帧计算单位移动，根据客户端的移动方向更新移动速度向量，并把最新的单位位置和移动速度向量发送给客户端。

### 2)服务器端行为的伪代码：

	global pos                          -- 单位的位置(pos.x,pos.y)
	global v                            -- 单位的移动速度向量(v.x,v.y)

	LogicFrameUpdate(dt):               -- 服务器端逻辑帧调用，比如每秒5次
		pos+=v*dt                   -- 计算单位的移动
		v=UpdateVectorFromMessage() -- 在移动结束后，对客户端的操作消息进行解析，获取到新的移动速度向量
		SendMessage(pos,v)          -- 把单位的位置和移动速度向量发送给客户端

基于此，在服务器端的单位移动大致如图：

![](https://github.com/drinkwithwater/MoveSync/blob/master/image/back.png)

### 3)客户端行为的伪代码（初版）：

	global pos                       -- 单位的位置
	global v                         -- 单位的移动速度向量

	OnMessage(msg):                  -- 客户端收到服务器端消息的调用 
		pos=msg.pos              -- 更新单位位置
		v=msg.v                  -- 更新单位移动速度向量

	UIFrameUpdate(dt):               -- 客户端渲染帧调用
		pos+=v*dt                -- 单位移动

基于此，在客户端的单位移动大致如图：

![](https://github.com/drinkwithwater/MoveSync/blob/master/image/front1.png)

### 4)显然，在这种机制之下：

①如果网络稳定，那么服务器端的每段移动时间和客户端的每段移动时间一样，客户端将可以看到连续的移动效果。(废话)

②如果网络不稳定，那么我们看到的客户端效果将不会是连续的效果，而是如上图那样一跳一跳的样子。

实际上，网络不稳定导致的移动不连续，源自于单位位置突然的偏移量，因为客户端的pos直接被赋值为服务器端消息中的pos，如图中的虚线所示：

![](https://github.com/drinkwithwater/MoveSync/blob/master/image/front2.png)


所以针对这种情况，我们将这个突然的偏移量分散到后续的若干帧或若干秒（比如20帧）当中即可。

更改客户端逻辑如下：

	global pos                              -- 单位的位置
	global v                                -- 单位的移动速度向量
	global offset                           -- 
	global fakeFrame                        --
	OnMessage(msg):                         -- 客户端收到服务器端消息的调用 
		offset=msg.pos-pos              --
		fakeFrame=20                    --
		v=msg.v                         -- 更新单位移动速度向量
    
	UIFrameUpdate(dt):                      -- 客户端渲染帧调用
		if fakeFrame>0:
			pos+=v*dt+offset/20     -- 单位移动
			fakeFrame--
		else:
			pos+=v*dt               -- 单位移动







