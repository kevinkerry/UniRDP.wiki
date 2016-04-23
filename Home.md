Welcome to the UniRDP wiki!
服务方法应使用动词短语及业务概念的服务定义，首字母小写，如 addOrder() 不要 AddOrder() 动词在前，
如 addOrder() 不要 orderAdd(),动词前缀往往表达特定的含义，参考如下表：

| 前缀名 | 意义 | 举例 |
| :-- | :-- | :-- |
| search | 搜索 | searchUsers() |
| get | 获得（一般直接可以获得需要的数据，常用与获得bean的属性值） | getName() |
| find | 查找多个对象(通过一系列的条件比对而找到需要的数据) | findNewSupplier() |
| modify | 修改某个领域对象 | modifyUserProfile() |
| create | 创建 | createOrder() |
| delete | 删除 | deleteOrder() |
| remove | 移除，从某个集合中移除 | removeOrder() |
| reset | 重置 | resetPasswd() |
| add | 创建，暗示新创建的对象属于某个集合 | addPaidOrder() |
| init 或 initialize | 初始化，暗示会做些诸如获取资源等特殊动作 | initializeObjectPool |
| destroy | 销毁，暗示会做些诸如释放资源的特殊动作 | destroyObjectPool |
| open | 打开 | openConnection() |
| close | 关闭 | closeConnection() |
| read | 读取 | readUserName() |
| write | 写入 | writeUserName() |
| set | 设置 | setName() |
| prepare | 准备 | prepareOrderList() |
| copy | 复制 | copyCustomerList() |
| calculate | 数值计算 | calculateCommission() |
| do | 执行某个过程或流程 | doOrderCancelJob() |
| dispatch | 判断程序流程转向 | dispatchUserRequest() |
| start | 开始 | startOrderProcessing() |
| stop | 结束 | stopOrderProcessing() |
| send | 发送某个消息或事件 | sendOrderPaidMessage() |
| receive | 接受消息或时间 | receiveOrderPaidMessgae() |
| respond | 响应用户动作 | responseOrderListItemClicked() |
| isXXXX | boolean方法定义 | isUsed() |
| hasXXXX | boolean方法定义 | hasEmail() |
| exists | boolean方法定义 | hasEmail() |