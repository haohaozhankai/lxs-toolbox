# 候的工具箱

![图标](icon-512.png)

一个为大学生做的安卓小工具：课表、天气、待办、倒数日，一个 App 全搞定。无服务器、无账号，所有数据只存在自己手机本地。

![功能展示](showcase-features.png)

## 功能

### 课表

![课表演示](demo-schedule.png?v=2)
- 粘贴教务系统日历链接，自动拉取最新课表；也可以用识别码导入课表
- 按日查看，左右翻页看前后日期，断网可看已缓存的课表
- 周课表视图：第 1–10 节 × 周一到周日，每门课固定颜色，可换背景图（相册选图、调模糊、内置多套素雅背景）
- 换教室提醒：某节课临时换了教室，卡片上标红提示，并提前通知
- 上课提醒：默认提前 30 分钟弹窗提醒（可自定义到秒），闹钟级排程，隔夜也不迟到

### 天气

![天气演示](demo-weather.png?v=2)
- 实时天气与逐日预报，地点自由切换
- 国家 → 省 → 市 → 区县逐级选择，带边打边搜，县级小地方也能搜到；国外地点同样逐级下钻
- 链接天气：贴多个天气链接持续跟踪，自动识别地点

### 待办

![待办演示](demo-todo.png?v=2)
- 添加、勾选、删除、拖动排序
- 待办提醒，时间精确到秒

### 倒数日

![倒数日演示](demo-countdown.png?v=2)
- 纪念日、生日、考试倒计时，支持农历
- 提前几天、提醒几次、每次几点，都可自定义

### 其他
- 四季植物绘分隔：春玉兰、夏荷塘、秋银杏枫、冬雪梅
- 模块顺序可拖动调整
- 备份码导出/导入，换手机不丢数据
- 检查更新：填入自己的更新源链接即可联网自更新
- 返回手势：先关弹窗、再回顶部、连滑两次退到后台，状态不丢

## 安装

到 [Releases](../../releases) 下载最新版 APK 安装即可。系统提示「未知来源」时允许安装一次。

首次使用建议：
1. 打开 App，在课表页粘贴你的教务日历链接，或用识别码导入课表
2. 设置里打开「精确闹钟」权限，电池设为不限制（华为手机在应用启动管理里改手动管理、三个开关全开），提醒才准点

## 检查更新配置

App 设置 → 检查更新，填入一个 version.json 的网址。格式：

```json
{"versionCode": 48, "versionName": "2.41", "notes": "更新说明", "apkUrl": "https://github.com/haohaozhankai/lxs-toolbox/releases/download/v2.41/lxs-toolbox.apk"}
```

把 version.json 放到自己的 GitHub 仓库，链接用 raw 地址：
`https://raw.githubusercontent.com/haohaozhankai/lxs-toolbox/main/version.json`

## 隐私

无服务器、无账号、不收集数据。课表、待办、倒数日、地点选择全部只存在本机。教务链接带有个人标识，请勿转发给他人。

## 系统要求

Android 7.0（API 24）及以上。

## 许可

本项目采用 [PolyForm Noncommercial License 1.0.0](LICENSE)：可以自由使用、修改、再发布改版，但**不允许商用**。


---

# Hou's Toolbox （候的工具箱）

An Android toolbox for university students: class timetable, weather, to-do list, and countdown days in one app. No server, no account — all data stays on your phone.

## Features

- **Timetable**: paste your school's calendar link to sync the latest schedule, or import via a recognition code; day view with paging, offline cache, week grid with per-course colors and custom background; room-change alerts; class reminders with alarm-level scheduling
- **Weather**: live weather and forecast, country → province → city → district picker with instant search, foreign locations included; link weather tracking with auto place recognition
- **To-do**: add, check, delete, drag to reorder, reminders precise to the second
- **Countdown**: anniversaries, birthdays, exams, lunar calendar support, customizable advance reminders
- **More**: four-seasons botanical dividers (magnolia, lotus, ginkgo, plum), drag-to-reorder modules, backup code export/import, in-app update check with your own update source, back-gesture navigation

## Install

Download the latest APK from [Releases](../../releases) and install it. Android 7.0 (API 24) or above.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE): free to use, modify, and redistribute modified versions, but **no commercial use**.
