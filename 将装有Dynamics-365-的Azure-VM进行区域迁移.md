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
8.

