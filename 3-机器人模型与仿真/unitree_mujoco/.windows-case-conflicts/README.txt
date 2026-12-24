Windows 文件名大小写冲突说明

原仓库在 unitree_robots/go2w/assets/ 下同时存在：
  - terrain.STL（大写扩展名，blob c6e29dbc06be0a324d2da625f36a2a3e24003340）
  - terrain.stl（小写扩展名，blob d0ec042bd09087ada645c33ab4189bf4db8d8f80）
两个文件大小相同（38084 字节），但内容不同。

Windows 文件系统不区分大小写，无法在同一个目录中同时检出这两个文件。
当前检出到工作区的是小写版本 terrain.stl；大写版本的原始内容保存在本目录：
  unitree_robots/go2w/assets/terrain.STL
本目录已加入子仓库的 .git/info/exclude，不影响 git status。
