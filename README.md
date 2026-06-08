# One More - FPS Enemy Test

## 项目简介

这是一个使用 Unreal Engine 5 打包的第一人称射击（FPS）游戏项目。项目名称为 `FPS_EnemyTest`，是一款用于测试敌人AI和战斗系统的FPS游戏。

## 项目结构

```
打包项目/
├── Engine/                          # Unreal Engine 核心文件
│   ├── Binaries/
│   │   └── ThirdParty/              # 第三方依赖库
│   │       ├── DbgHelp/             # Windows 调试帮助库
│   │       ├── MsQuic/              # MSQUIC 网络库
│   │       ├── NVIDIA/              # NVIDIA GPU 组件
│   │       ├── Ogg/                 # Ogg 音频解码库
│   │       ├── Vorbis/              # Vorbis 音频解码库
│   │       ├── Vulkan/              # Vulkan 图形API层
│   │       └── Windows/             # Windows 平台组件
│   ├── Config/                      # 引擎配置文件
│   ├── Content/                     # 引擎内置内容
│   ├── Extras/                      # 额外工具
│   │   ├── GPUDumpViewer/           # GPU 调试查看器
│   │   └── Redist/                  # VC 运行库
│   ├── Plugins/                     # 引擎插件
│   └── Saved/                       # 保存的配置和数据
│
├── FPS_EnemyTest/                   # 游戏项目主目录
│   ├── Binaries/
│   │   └── Win64/                   # Windows 64位可执行文件和DLL
│   │       ├── D3D12/              # DirectX 12 支持
│   │       ├── DML/                # DirectML 支持
│   │       ├── FPS_EnemyTest.exe   # 游戏主程序
│   │       └── *.dll               # 依赖的动态链接库
│   ├── Content/
│   │   └── Paks/                   # 游戏资源包
│   │       ├── FPS_EnemyTest-Windows.pak  # 主资源包
│   │       ├── *.ucas              # 内容块数据
│   │       └── *.utoc              # 内容表
│   └── Saved/
│       ├── Config/                 # 游戏配置
│       └── Logs/                   # 游戏日志
│
├── FPS_EnemyTest.exe               # 启动器
└── Manifest_*.txt                  # 文件清单
```

## 系统要求

### 最低配置
- **操作系统**: Windows 10 64-bit 或更高
- **处理器**: Intel Core i5 或 AMD Ryzen 5
- **内存**: 8 GB RAM
- **显卡**: NVIDIA GeForce GTX 1050 Ti / AMD Radeon RX 570
- **存储空间**: 至少 10 GB 可用空间

### 推荐配置
- **操作系统**: Windows 11 64-bit
- **处理器**: Intel Core i7 或 AMD Ryzen 7
- **内存**: 16 GB RAM
- **显卡**: NVIDIA GeForce RTX 3060 或更高
- **DirectX**: DirectX 12
- **存储空间**: 20 GB SSD

## 安装与运行

### 1. 直接运行
1. 解压所有文件到同一目录
2. 确保路径不包含中文字符
3. 双击 `FPS_EnemyTest.exe` 启动游戏

### 2. 使用启动器
1. 双击根目录的 `FPS_EnemyTest.exe` 启动器
2. 启动器将自动加载游戏主程序

### 3. 安装运行库（如提示）
- 运行 `Engine\Extras\Redist\en-us\vc_redist.x64.exe` 安装 Visual C++ 运行库

## 第三方依赖

| 库名称 | 版本 | 用途 |
|--------|------|------|
| NVIDIA NVAPI | 最新 | GPU 功能和光线追踪支持 |
| Vulkan SDK | 最新 | Vulkan 图形API支持 |
| DirectX 12 | - | Windows 图形和计算支持 |
| DirectML | - | 机器学习推理加速 |
| MSQUIC | v220 | 网络通信 |
| Ogg/Vorbis | - | 音频解码 |
| Boost | 1.81+ | C++ 标准库扩展 |
| Intel TBB | 12+ | 多线程支持 |
| onnxruntime | - | ONNX 模型推理 |

## 文件清单说明

- `Manifest_DebugFiles_Win64.txt` - 调试文件列表
- `Manifest_NonUFSFiles_Win64.txt` - 非UFS文件列表
- `Manifest_UFSFiles_Win64.txt` - UFS资源文件列表

## 注意事项

1. **路径要求**: 安装路径最好不要包含中文字符或特殊符号
2. **管理员权限**: 首次运行可能需要管理员权限
3. **杀毒软件**: 部分杀毒软件可能误报，请添加信任
4. **防火墙**: 首次运行请允许网络连接

## 故障排除

### 游戏无法启动
1. 检查是否安装了最新的 Visual C++ 运行库
2. 确保显卡驱动是最新版本
3. 尝试以管理员身份运行
4. 检查 Windows 10/11 是否已更新

### 性能问题
1. 在 `Saved\Config\Windows\GameUserSettings.ini` 中调整画质设置
2. 降低游戏内画质选项
3. 确保后台没有其他占用大量资源的程序

### 显示问题
1. 确保使用 DirectX 12 或 Vulkan
2. 更新显卡驱动
3. 检查显示器连接

## 开发信息

- **引擎版本**: Unreal Engine 5
- **打包平台**: Windows 64-bit
- **烘焙方式**: PAK 文件
- **项目名称**: FPS_EnemyTest
- **Build 配置**: Shipping (发布版)

## 相关文件

- 游戏日志: `FPS_EnemyTest\Saved\Logs\FPS_EnemyTest.log`
- 崩溃报告: `FPS_EnemyTest\Saved\Config\CrashReportClient\`

## 许可证

本项目为 Unreal Engine 打包项目，仅供学习和参考使用。
