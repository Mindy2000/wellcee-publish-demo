# Wellcee 房源发布原型

**Independent interaction design study**　·　HTML / CSS / JavaScript

一套可以在浏览器里体验的租房发布流程。中途关掉页面，回来可以接着填。租金、位置或面积变了，系统会提醒你核对已经整理好的描述。

独立设计练习，与 Wellcee 官方无关联。地图为示意图，完成操作只在本地显示结果，不连接真实账号或房源服务。

<p align="center">
  <img src="docs/showcase/form.png" alt="房屋信息表单" width="31%">
  <img src="docs/showcase/recover.png" alt="刷新后提示继续填写" width="31%">
  <img src="docs/showcase/check.png" alt="缺少城市和位置的提示" width="31%">
</p>

## 三个可以动手试的场景

下载并打开 [index.html](index.html)。建议在同一浏览器下使用虚构房源信息和示例图。

1. **恢复一份草稿**　选整租，把面积填为 88，点击「存草稿」。刷新并选择「继续填写」，核对面积。
2. **定位遗漏的字段**　先不填城市，点击「预览并发布」，观察页面如何引导你回到位置字段。
3. **改完价格再看描述**　补足必填项，使用「根据已填信息整理」，再修改租金。预览时检查提醒并重新核对描述。

## 数据如何流转

![核心流程](docs/showcase/architecture.svg)

`save` 将可保存的数据写入 `localStorage`。`factSignature` 记录生成描述时的关键房源信息，`submit` 负责检查字段、过期提示和用户确认。

文字和照片占用当前浏览器的存储空间，视频恢复后需要重新选择。切换设备或清理浏览器数据会影响草稿。请勿输入真实门牌号、联系方式或证件信息。
