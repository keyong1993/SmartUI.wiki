## <span id="s1">开发指南</span>
 > SmartUI是用于构建Wpf项目的一套基础UI库，内置了丰富的控件样式以及自定义组件，整体风格类似于前端的Element
### <span id="s1_1">运行环境</span>
&nbsp; 项目依赖于CalcBinding2.4.0.0版本，目标版本不低于.NET Framework4.7.2
### <span id="s1_2">安装</span>
&nbsp; `Install-Package SmartUI`
### <span id="s1_3">快速上手</span>
``` csharp
<Application x:Class="SmartUI.Demo.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:SmartUI.Demo"
             StartupUri="MainWindow.xaml">
    <Application.Resources>
        <ResourceDictionary Source="pack://application:,,,/SmartUI;component/Themes/Default.xaml" />
    </Application.Resources>
</Application>
```
## <span id="s2">组件</span>
### <span id="s2_1">Basic</span>
#### <span id="s_2_1_1">PackIcon</span>
### <span id="s2_2">Form</span>
### <span id="s2_3">Data</span>
### <span id="s2_4">Notice</span>
### <span id="s2_5">Navigation</span>
### <span id="s2_6">Others</span>