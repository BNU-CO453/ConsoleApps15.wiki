# .NET MAUI (Multi-platform App User Interface)
This is a development based on Xamarin Forms which uses Xaml.  It will enable native development (i.e. not web development) on Windows, Android, IOS, Linux, Samsung TV and a whole load of other devices.  It is available now in a preview of .NET 6 with MAUI.

[.NET MAUI Open Source](https://github.com/dotnet/maui)     
[YouTube Video: Introduction to .NET MAUI](https://www.youtube.com/watch?v=fPEdgXeqhE4&ab_channel=dotNET)    
.NET MAUI is based on Xamarin Forms which has been available for since 2014     
[Xamarin Forms](https://dotnet.microsoft.com/apps/xamarin/xamarin-forms)
# Xamarin Forms UI
[Installing Xamarin Forms in Visual Studio](https://docs.microsoft.com/en-gb/xamarin/get-started/installation/?pivots=windows)    
[Your First Xamarin App](https://docs.microsoft.com/en-gb/xamarin/get-started/first-app/?pivots=windows)    
[User Interface Controls](https://docs.microsoft.com/en-gb/xamarin/xamarin-forms/user-interface/controls/pages)    
[Book: Creating Mobile Apps with Xamarin Forms](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/creating-mobile-apps-xamarin-forms/)
# Setup Devices for Development
[Getting Started with Android](https://docs.microsoft.com/en-us/xamarin/android/get-started/installation/set-up-device-for-development)      
With Android devices you can set up the phone for development using USB or Wifi.  To use wifi connection Android has a tool called adb 
(Android Device Bridge) part of [Android Platform-Tools](https://developer.android.com/studio/releases/platform-tools) which has 
to be installed on your computer first.  The phone also needs to be first connected for development via USB.
You can then tell the adb to listen to port 5555 using your command prompt (console window)

> adb tcpip 5555

and then connect to mobile phone by using your mobile phone's IP address e.g.:-

> adb connect 192.168.1.110:5555



