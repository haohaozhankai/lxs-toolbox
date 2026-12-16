# 候的工具箱

![图标](icon-512.png)

一个为大学生做的安卓小工具：课表、天气、待办、倒数日，一个 App 全搞定。无服务器、无账号，所有数据只存在自己手机本地。

![功能展示](showcase-features-v3.png)

## 功能

### 课表

![课表演示](demo-schedule-v7.png)
- 粘贴教务系统日历链接，自动拉取最新课表；也可以用识别码导入课表
- 按日查看，左右翻页看前后日期，断网可看已缓存的课表
- 周课表视图：第 1–10 节 × 周一到周日，每门课固定颜色，可换背景图（相册选图、调模糊、内置多套素雅背景）
- 换教室提醒：某节课临时换了教室，卡片上标红提示，并提前通知
- 上课提醒：默认提前 30 分钟弹窗提醒（可自定义到秒），闹钟级排程，隔夜也不迟到
- 日课表顺序不变，正在上/马上上的那节原地变蓝，显示还有多久下课/上课

### 天气

![天气演示](demo-weather-v5.png)
- 实时天气与逐日预报，地点自由切换
- 国家 → 省 → 市 → 区县逐级选择，带边打边搜，县级小地方也能搜到；国外地点同样逐级下钻
- 链接天气：贴多个天气链接持续跟踪，自动识别地点

### 待办

![待办演示](demo-todo-v5.png)
- 添加、勾选、删除、拖动排序
- 待办提醒，时间精确到秒

### 倒数日

![倒数日演示](demo-countdown-v5.png)
- 纪念日、生日、考试倒计时，支持农历
- 提前几天、提醒几次、每次几点，都可自定义
- 截图识别导入：把原来倒数日 App 的截图发给任意 AI，粘贴识别码即可批量导入，农历生日也认

### 其他
- 四季分隔图：春花蝴蝶、夏日纸船、秋枫纸船、雪地狐狸与纸船
- 长按底部功能栏（课表/天气/待办/倒数日）任意一项不放、上下拖动，即可调整四个模块的顺序
- 备份码导出/导入，换手机不丢数据
- 返回手势：先关弹窗、再回顶部、连滑两次退到后台，状态不丢
- 提醒自检：设置里一眼看到下一条提醒几点响、精确闹钟与电池豁免是否开启，提醒不准先查这里
- 数据备份：导出/导入备份码，换手机、重装时恢复全部数据
- 检查更新：设置里一键检查，当前版本一目了然，有新版直接跳转下载
- 新手教程：第一次打开自动按课表、天气、待办、倒数日、设置顺序介绍全部功能，设置里可重看
- 课表设置在课表右上角，课表背景在课表设置里

## 安装

到 [Releases](../../releases) 下载最新版 APK 安装即可。系统提示「未知来源」时允许安装一次。

首次使用建议：
1. 打开 App，在课表页粘贴你的教务日历链接，或用识别码导入课表
2. 设置里打开「精确闹钟」权限，电池设为不限制（华为手机在应用启动管理里改手动管理、三个开关全开），提醒才准点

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
- **More**: four-seasons dividers (spring blossom and butterfly, summer paper boat, autumn maple, winter fox and paper boat), drag-to-reorder modules, backup code export/import, in-app update check with your own update source, back-gesture navigation
- Long-press the bottom tab bar (Timetable / Weather / To-do / Countdown) and drag to reorder the four modules
- Reminder self-check: see when the next reminder fires and whether exact-alarm / battery exemptions are on
- Backup code export/import to restore everything on a new phone
- One-tap update check with built-in update source
- Countdown screenshot import: send a screenshot of your old countdown app to any AI and paste the code to import in bulk, lunar birthdays included
- Beginner tutorial on first launch, walking through timetable, weather, to-do, countdown and settings; replayable from settings

## Install

Download the latest APK from [Releases](../../releases) and install it. Android 7.0 (API 24) or above.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE): free to use, modify, and redistribute modified versions, but **no commercial use**.
