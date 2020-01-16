<div align=center>
<img src="https://raw.githubusercontent.com/Danie1s/Tiercel/master/Images/logo.png"/>
</div>


[![Version](https://img.shields.io/cocoapods/v/Tiercel.svg?style=flat)](http://cocoapods.org/pods/Tiercel)
[![Platform](https://img.shields.io/cocoapods/p/Tiercel.svg?style=flat)](http://cocoapods.org/pods/Tiercel)
[![Language](https://img.shields.io/badge/language-swift-red.svg?style=flat)]()
[![SPM](https://img.shields.io/badge/SPM-supported-DE5C43.svg?style=flat)](https://swift.org/package-manager/)
[![Support](https://img.shields.io/badge/support-iOS%2010%2B%20-brightgreen.svg?style=flat)](https://www.apple.com/nl/ios/)
[![License](https://img.shields.io/cocoapods/l/Tiercel.svg?style=flat)](http://cocoapods.org/pods/Tiercel)

Tiercel 是一个简单易用、功能丰富的纯 Swift 下载框架，支持原生级别后台下载，拥有强大的任务管理功能，可以满足下载类 APP 的大部分需求。

如果你使用的开发语言是 Objective-C ，可以使用 [TiercelObjCBridge](https://github.com/Danie1s/TiercelObjCBridge) 进行桥接

## 特性

- [x] 支持原生级别的后台下载
- [x] 支持离线断点续传，App 无论 crash 还是被手动 Kill 都可以恢复下载
- [x] 拥有精细的任务管理，每个下载任务都可以单独操作和管理
- [x] 支持创建多个下载模块，每个模块互不影响
- [x] 每个下载模块拥有单独的管理者，可以对总任务进行操作和管理
- [x] 支持批量操作
- [x] 内置了下载速度、剩余时间等常见的下载信息
- [x] 支持自定义日志
- [x] 支持下载任务排序
- [x] 链式语法调用
- [x] 支持控制下载任务的最大并发数
- [x] 支持文件校验
- [x] 线程安全



## 环境要求

- iOS 10.0+
- Xcode 11.0+
- Swift 5.0+