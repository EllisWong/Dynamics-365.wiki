
# 模拟需求背景
当前我有一个Dynamics 365（On-Premise）的系统安装在Azure虚拟机上，区域为日本东部，客户想将这些资源迁移到亚太区域
虚拟机包含：
1. AD虚拟机（Domain Service）
2. 应用服务器（安装Dynamics 365 及 SQL Server）

# 使用的Azure提供的工具：
[Azure资源移动器](https://docs.microsoft.com/zh-cn/azure/azure-resource-manager/management/overview)

# 工作步骤
1.打开Azure 资源移动器，并选择【跨区域移动】
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190609269-1ffbbbda-ac6c-4b1a-98c3-fed81624fad4.png">
2.设置【迁移源区域】和【迁移目标区域】
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190610585-a018ddd2-4ec3-4fa0-bb48-b1d3a626668a.png">
3.添加需要迁移的资源（当前我选择两个VM资源，其实可以选择所有，因为后续检测依赖项的时候需要你继续添加）
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190611505-244e77cf-0457-4d8d-ba78-1480b805211a.png">
4.确认信息并点击【下一步】
<img width="1678" alt="image" src="https://user-images.githubusercontent.com/3375858/190611831-0c7e5dbc-31f9-4728-8eb1-294db7c8c4ea.png">
5.确认信息并点击【继续】
<img width="1678" alt="image" src="https://user-images.githubusercontent.com/3375858/190611977-9265f865-2a0c-459b-b136-1a6d8753a1b0.png">
6.验证依赖项
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190612716-5c0d32be-1fd0-41bc-93b5-0465c8e16814.png">
7.添加依赖项
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190613023-a88fede2-23aa-4b52-8391-0f16e2fe2fab.png">
8.当依赖项添加进去后，再次点击【验证依赖项】
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190613439-4a66e384-6850-4897-8e46-2645281fd89d.png">
9.按照微软操作文档的说明，首先要将【资源组】先进行迁移（确定迁移的资源状态为「准备挂起」）
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190613997-ba119199-3226-4e75-802f-d59bb1df273f.png">
10.当迁移的资源状态为「启动挂起」后，选择资源并点击【启动移动】
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190614555-1ab87c74-f616-4d78-ab64-a4fd701f537f.png">
11.当迁移的资源状态为「提交挂起」后，选择资源并点击【提交移动】（如果想放弃操作，点击【放弃提交】即可）
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190615053-921de43c-ed58-4cb9-a069-b344eea3f010.png">
12.删除资源（建议确保所有资源在目标区域运行正常后才删除）
<img width="1678" alt="image" src="https://user-images.githubusercontent.com/3375858/190615580-385c80b4-f60e-48ff-9374-92a54b8fabb5.png">
13.重复步骤9-12，将剩余的资源一并迁移,确保所有资源在「“启动移动”挂起」状态后再点击【启动移动】
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190618534-de91a73d-8614-46fd-a402-3012ffc5c85f.png">



