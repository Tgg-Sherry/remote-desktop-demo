# RemoteAssist

Windows C++ 桌面应用练习，包含一个 MFC 客户端和一个控制台服务端。当前版本支持本地界面测试和服务端启动检查，尚未实现网络连接或远程操作。

## 构建

1. 在 Windows 上安装 Visual Studio 2026、使用 C++ 的桌面开发工作负载、MSVC v145 对应的 MFC 组件和 Windows SDK。
2. 打开仓库根目录的 `RemoteAssist.slnx`，选择 **Debug | x64**。
3. 在“生成”菜单选择“重新生成解决方案”。两个程序默认输出到 `x64\Debug\`。

也可以在 Visual Studio 开发人员 PowerShell 中进入仓库根目录，执行以下命令。

```powershell
msbuild .\RemoteAssist.slnx /t:Rebuild /p:Configuration=Debug /p:Platform=x64
```

## 本地验证

在解决方案资源管理器中右键要运行的项目，选择“设为启动项目”，然后按 Ctrl + F5。两个项目可以单独验证。

- **AssistClient** 启动时显示 `127.0.0.1`、端口 `9000` 和“客户端已启动”。把端口改成 `8888`，连续点击两次“本地测试”。状态应变为“界面正常”，日志保留启动行并新增两条包含 `8888` 的记录。
- **AssistServer** 启动时输出 `[INFO] Server started.`。按回车退出。当前程序只打印启动信息，尚未监听端口。
