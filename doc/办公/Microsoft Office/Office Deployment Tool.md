The Office Deployment Tool (ODT) is a command-line tool that you can use to download and deploy Microsoft 365 Apps to your client computers.

## 1. 定制

访问  [Office Customization Tool](https://config.office.com/deploymentsettings)

### 1.1. 自定义配置

部署设置

```
体系结构：64 位
Office 套件：Office LTSC Professional Plus 2024 - Volume License
更新频道：Office LTSC 2024 Perpetual Enterprise
应用：Word，Excel，PowerPoint
语言：匹配操作系统
授权和激活：自动接受许可条款
```

### 1.2. 导出配置

导出

![Export](./../../../image/Office%20Deployment%20Tool/Export.png)

保留当前设置

![Keep Current Settings](./../../../image/Office%20Deployment%20Tool/Keep%20Current%20Settings.png)

将配置导出到 XML

![Export configuration to XML](./../../../image/Office%20Deployment%20Tool/Export%20configuration%20to%20XML.png)

## 2. 部署

下载 [Office Deployment Tool](https://go.microsoft.com/fwlink/p/?LinkID=626065)

运行后释放程序到 `Configuration.xml` 所在目录

以管理员身份运行 PowerShell 进行部署

```
PS C:\Windows\system32> .\setup.exe /configure .\Configuration.xml
```

## 3. Activation

Activation

```
PS C:\Windows\system32> irm https://get.activated.win | iex
```

---

**References**

- [Overview of the Office Customization Tool](https://learn.microsoft.com/en-us/microsoft-365-apps/admin-center/overview-office-customization-tool)
- [Overview of the Office Deployment Tool](https://learn.microsoft.com/en-us/microsoft-365-apps/deploy/overview-office-deployment-tool)

