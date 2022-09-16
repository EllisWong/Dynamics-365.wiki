# 模拟需求背景
当前我有一个Dynamics 365（On-Premise）的系统安装在Azure虚拟机上，区域为日本东部，客户想将这些资源迁移到亚太区域
虚拟机包含：
1. AD虚拟机（Domain Service）
2. 应用服务器（安装Dynamics 365 及 SQL Server）

# 使用的Azure提供的工具：
[Azure资源移动器](https://docs.microsoft.com/zh-cn/azure/azure-resource-manager/management/overview)

# 工作步骤
## 1. 打开Azure 资源移动器，并选择【跨区域移动】
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190609269-1ffbbbda-ac6c-4b1a-98c3-fed81624fad4.png">
## 2. 设置迁移源区域和迁移目标区域
<img width="1679" alt="image" src="https://user-images.githubusercontent.com/3375858/190610585-a018ddd2-4ec3-4fa0-bb48-b1d3a626668a.png">
