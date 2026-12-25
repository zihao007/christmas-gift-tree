# 给小明同学的圣诞礼物树

在线打开：<https://zihao007.github.io/christmas-gift-tree/>

- 线上版把 3D 场景和交互打包进 index.html（约 0.9 MB，普通脚本，不用 ES 模块/importmap），微信、Safari、Chrome 都能直接打开。
- 手势模型（WebAssembly + 手部模型，约 21 MB）放在 `lib/`、`models/`，只有点「手势」时才按需加载；不点就不下载。
- 离线单文件版（13 MB，双击即开、手势资源全部内嵌）保存在本地电脑。
- 手势识别需要 HTTPS（或 localhost）与摄像头，在本机完成，不会上传画面。
- 个人化改动：收礼人「小明同学」、祝福语「天天开心，送你的增肌圣诞树」、默认「壁炉客厅」场景等。原项目：<https://github.com/cyberdaddyleo/Chrismas-gift-tree>（@赛博老爸）。
