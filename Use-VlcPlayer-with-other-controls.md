VlcPlayer 提供很多方式用于呈现视频，VlcPlayer 控件提供一个经过多重优化的呈现视频的方式，如果没有特殊需求，我们强烈推荐使用 VlcPlayer 来呈现视频图像，VlcPlayer 支持动态修正 DAR 与 SAR，这可能改善某些视频的显示比例错误问题（[#32](https://github.com/higankanshi/xZune.Vlc/issues/32)），并且 VlcPlayer 还支持与 DVD 菜单的鼠标交互（[#5](https://github.com/higankanshi/xZune.Vlc/issues/5)），当然我们仍然提供通过其他控件来呈现视频的方法，这可能有利于在基于 MVVM 的应用中播放视频。

## Create VlcPlayer in C# code.  
本小节将讲述如何在 C# 代码中新建 VlcPlayer。 

## Display video with Image control.   
本小节将描述如何使用 Image 控件来呈现视频。  

## Display video with ThreadSeparatedImage control.  
本小节将描述如何使用 ThreadSeparatedImage  来呈现视频。

## Provide VideoSource for other controls.  
本小节将描述如何为其他控件提供可用于呈现视频的 VideoSource。