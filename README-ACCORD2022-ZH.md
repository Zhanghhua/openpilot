# 2022款本田雅阁专用中文简洁版（dragonpilot d2 基础）

## 适配
- 车型：2022款本田雅阁燃油顶配（Honda Sensing，Bosch A 线束）
- 设备：一加3T A3010（EON/C2 类）+ 黑色 Panda
- 系统：TWRP 一体包包含 NEOS20（OTA 哈希与官方 manifest 一致）+ 社区 recovery/boot 补丁（非官方签名），刷机顺序见 Release 说明

## 预设（首次启动默认）
- 界面语言：简体中文（main_zh-CHS，翻译文件随 d2 自带）
- 单位：公制 km/h（IsMetric=1）
- 横向版：只做车道居中，纵向用原车 ACC（全速跟车、停车跟随靠原车）
- ExperimentalLongitudinalEnabled=0、ExperimentalMode=0（实验纵向关，保留原车 CMBS/AEB）
- dp_alka=0（首测关，确认基础功能正常后再自行开启）
- 其余 dragonpilot 实验项默认关，界面保持简洁
- 车道居中最低速度为官方限值约 4.8 km/h，未做任何安全限值修改

## 首测检查清单（停车静态确认后再上路）
1. 指纹识别：确认识别为 Honda Accord（2018-22），识别不了/只有行车记录仪模式立即停用，不要强制选车型
2. 仪表无转向/刹车/ACC/LKAS 故障灯，CAN 无断连
3. 原车 ACC 能正常开启跟车，CMBS 无故障
4. 低速封闭场地先试车道居中介入与退出，方向盘无抖动/抢夺，退出无延迟
5. 设备无过热、反复重启、摄像头异常

## 风险与恢复
- 本版本未经真机验证，刷机与上路风险自担
- TWRP 刷入前脚本会备份旧 /data/openpilot 到 /data/openpilot-backup-<时间>
- 失败恢复：TWRP 里删除 /data/openpilot，把备份目录改名回 openpilot，或重刷原 d2 包
- 出现故障灯、指纹错误、转向异常立即停用
