# Report Server的认证方式
SSO 不管是对外部集成还是内部，基本上在每一个项目上都有这样的需求。本文只要针对SSRS/PowerBI Server 如何实施单点登录。
其实微软文档已经明确指出了目前SSRS默认使用的是Windows 集成安全或基本身份验证，也就是我们平时见到的弹出一个输入框要求输入账号密码的形式.

https://docs.microsoft.com/en-us/sql/reporting-services/security/authentication-with-the-report-server?view=sql-server-ver16

1. [Security Extensions Overview - Reporting Services (SSRS)](https://docs.microsoft.com/en-us/sql/reporting-services/extensions/security-extension/security-extensions-overview?view=sql-server-ver16)
2. [Authentication in Reporting Services](https://docs.microsoft.com/en-us/sql/reporting-services/extensions/security-extension/authentication-in-reporting-services?view=sql-server-ver16). 
3. [Authorization in Reporting Services](https://docs.microsoft.com/en-us/sql/reporting-services/extensions/security-extension/authorization-in-reporting-services?view=sql-server-ver16)
4. [Microsoft GitHub Sample](https://github.com/microsoft/Reporting-Services)