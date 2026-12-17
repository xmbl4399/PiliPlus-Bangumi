基于 PiliPlus 2.2.1-ohos-5（鸿蒙版）二次开发，接入 Bangumi（bgm.tv）数据。

## 本次更新

- **修复新番表 / 月份页滑动闪回**：滑到分组边界时列表会被拽回上一组，导致后面的分组（如周二及更早）看不到
  - 根因：`flutter_staggered_grid_view 0.7.0` 的 `SliverMasonryGrid` 在布局校正阶段抛出负 `scrollOffsetCorrection`（滑入下一组时部分列仍有残留偏移）
  - 处理：新番表、月份列表、骨架屏全部改回等高 `SliverGrid`（`childAspectRatio 0.75`、`mainAxisExtent 46`），bangumi 页不再使用瀑布流
- 动画四分类（TV / WEB / OVA / 剧场版）统一在封面左上角贴题材 tag
- 其余与 `2.2.1-ohos-5` 相同：新番表 60 分钟缓存、空结果 30 分钟短缓存、月份流式加载（首屏 2 个月，距底 800px 预取）、骨架屏、清理番剧缓存入口

## 说明

- 本包为 **未签名** release HAP，安装前需自行签名
- 版本：`2.2.1-ohos-5`（versionCode 6661）

## 校验

```
SHA256  DBF387F3BA01A46DC73BA7B1EAB2C9518B1527EE2FFE372333785F89CA8C737D
文件    PiliPlus-Bangumi_2.2.1-ohos-5_unsigned_v2.hap (~31.9 MB)
```
