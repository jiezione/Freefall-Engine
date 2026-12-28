# Freefall-Engine

Freefall 控制台专用的引擎镜像仓库。

本仓库不含任何源码，只做一件事：每天检查上游 walidboulanouar/freefall 有没有新版本，
有就把 Windows 安装包（Freefall-windows-x64.msi）和 SHA256SUMS 下载并挂到本仓库的 Release 上。

Freefall 控制台的"下载引擎"功能从这里取包，这样即使上游仓库失效，引擎包依然可下载。
