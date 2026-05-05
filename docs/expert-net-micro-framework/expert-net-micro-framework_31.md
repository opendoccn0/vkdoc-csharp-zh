# 第 12 章 ■ 硬件仿真

**清单 12-26.** *Emulator.targets*

```
<Project xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
...
<Target Name="RegisterEmulator" Condition=" '$(EmulatorId)' != '' " >
<RegisterEmulator
**AddtionalCommandLineOptions="$(EmulatorCommandLineOptions)"**
**Config="$(EmulatorConfig)"**
SubkeyName="$(EmulatorId)"
Name="$(EmulatorName)"
CurrentUser="$(EmulatorCurrentUser)"
Path="$(OutDir)$(TargetFileName)" />
</Target>
</Project>
```

> **警告** 仅建议有经验的用户修改 .NET Micro Framework SDK 的全局生成文件——你必须清楚自己在做什么，并且有充分的理由。常见场景不需要修改生成文件。

现在，可以通过仿真器的项目文件添加配置文件或额外的命令行选项（见清单 12-27）。这样，每个仿真器都可以单独配置，并且在使用 Visual Studio 构建仿真器时，这些信息会被添加到注册表中。

**清单 12-27.** *MFEmulator1.csproj*

```
<Project DefaultTargets="Build"
xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
<PropertyGroup>
<Configuration Condition=" '$(Configuration)' == '' ">Debug</Configuration>
<Platform Condition=" '$(Platform)' == '' ">AnyCPU</Platform>
<ProductVersion>8.0.50727</ProductVersion>
<SchemaVersion>2.0</SchemaVersion>
<ProjectGuid>{8CFAAB2C-BCA4-4217-AA52-2FB2F48C11A9}</ProjectGuid>
<OutputType>WinExe</OutputType>
<AppDesignerFolder>Properties</AppDesignerFolder>
<RootNamespace>MFEmulator1</RootNamespace>
<AssemblyName>MFEmulator1</AssemblyName>
<EmulatorId>{7273aa6c-3c7e-4a68-ab12-6a0953ab5baf}</EmulatorId>
```



`<EmulatorCommandLineOptions>/verbose</EmulatorCommandLineOptions>`

`<Config>"c:\Documents\myconfig.emulatorconfig"</Config>`

`</PropertyGroup>`

`...`

`</Project>`

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book Page 359 Tuesday, March 25, 2008 3:47 PM

