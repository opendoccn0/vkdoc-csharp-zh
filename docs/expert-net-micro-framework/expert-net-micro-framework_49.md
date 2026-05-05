# .NET Micro Framework 专家指南

- .NET Micro Framework 专家指南
- 内容概览
- 目录
- 关于作者
- 关于技术审校
- 致谢
- 引言
- 介绍 .NET Micro Framework
  - 什么是 .NET Micro Framework？
  - .NET Micro Framework 的历史
  - 开发动机
    - 过去的嵌入式开发
    - 一种不同的方法
    - 托管代码的优势
    - .NET Micro Framework 的适用场景
    - 框架的局限性
    - 许可协议
    - .NET Micro Framework 的优势
    - .NET Micro Framework 与 Windows SideShow
  - 技术概览
    - 介绍可引导运行时环境
    - 架构
      - 用户代码层
      - 基类库层
      - TinyCLR
      - 硬件层
    - 为 .NET Micro Framework 编译
    - 目标平台
    - 平台移植
  - 更多信息链接
  - 本章小结
- 设备
  - 飞思卡尔 i.MXS 开发套件
  - Device Solutions Meridian 和 Tahoe
    - Meridian CPU
    - Tahoe 开发套件
  - Digi International 的嵌入式开发产品
    - Digi Connect ME
      - Digi Connect 模块
      - 开发套件
    - Digi ConnectCore 9P 9215
  - SJJ Embedded Micro Solutions 嵌入式开发套件
  - Crossbow Imote2.NET 版
    - 模块
    - 多传感器板
    - 开发套件
  - Adeneo 移植版
    - PHYTEC phyCORE-LPC3180
    - Atmel AT91SAM9261
  - GHI Electronics 嵌入式大师
    - 嵌入式大师模块
    - 开发套件
  - emtrion HiCO.ARM9
    - HiCO.ARM9 核心模块
    - 开发套件
  - 本章小结
- 入门指南
  - 准备系统
    - 系统要求
    - 安装 .NET Micro Framework SDK
  - 使用 Visual Studio 和 .NET Micro Framework
    - 创建新项目
    - 您的第一个 .NET Micro Framework 应用程序
  - Visual Studio 工作区
    - 设置项目属性
    - 生成、部署、执行和调试
  - .NET Micro Framework SDK
    - 文件结构
    - 基类库运行时程序集
    - MFDeploy 工具
      - 使用 MFDeploy 进行部署
      - 签名代码
      - 自动化 MFDeploy
    - TFConvert 工具
  - 本章小结
- 介绍 .NET Micro Framework 基类库
  - 用于诊断的文本输出
  - 暂停程序执行
  - 设置和获取系统时间与时区
  - 使用定时器
  - 使用字符串
    - System.String 类
    - 连接字符串
    - 编码字符串
  - 使用数组
    - 多维数组
    - 合并字节数组
    - 提取数组范围
    - 合并和复制非字节数组
    - 整数与字节数组
  - 使用集合
    - 理解 ArrayList 类
    - 使用 ArrayList 类
  - 处理数字
    - 实型十进制数
    - 十六进制数字输出
    - 解析数字
  - 数学函数
  - 异常处理
    - 抛出异常
    - 捕获异常
    - finally 块
    - 处理多种异常类型
    - 从异常中获取信息
    - 重新抛出异常
  - 本章小结
- 访问硬件
  - 什么是 GPIO 端口？
    - 输出端口
    - 输入端口
    - 中断端口
    - 边沿触发
    - 电平触发
    - 三态端口
  - RS232 串行端口
    - SerialPort 类
    - 发送数据
    - 接收数据
    - 请求-响应方法
  - 引脚使用与保留
    - 为什么要保留引脚？
    - HardwareProvider 类
    - 自定义硬件提供程序
  - I²C 总线
    - 使用 .NET Micro Framework 访问 I²C 设备
    - 10 位地址



#### TI TMP100 温度传感器的托管驱动程序
- I²C 的硬件提供程序

### SPI 总线
- 使用 .NET Micro Framework 访问 SPI 设备
- AD124S101 AD 转换器的托管驱动程序
- SPI 的硬件提供程序

### 其他硬件
- PWM
- 带文件系统的大容量存储设备
- USB

## 获取电源和充电状态信息

### 获取处理器速度信息

### 系统识别

### 总结

