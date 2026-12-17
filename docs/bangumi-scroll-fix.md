# 新番表惯性滑动闪回：根因与修复

## 现象

在「新番表」从今天分组往下滑到下一组（如周三）时，列表会突然闪回上一组附近，导致后面的分组（周二及更早）滑不到。

## 排查结论

- 与新番表的 `/calendar` 请求无关（单次请求、无分段加载），也不是顶栏收起动画或刷新导致。
- 滚动指标日志（debug 版 + `ScrollController` 监听）显示：惯性滑行中 `pixels ≈ 1005` 瞬间变成 `306`，同时 `maxScrollExtent` 从估算值 `7472.0` 修正为 `7148.3`。
- 在 Flutter SDK 临时插桩 `ScrollPosition.correctBy` 与 `RenderViewport._attemptLayout` 后确认：

```
[scrollwho] corr=-671.06 child=RenderSliverPadding scrollOffset=921.1 preceding=42.0
[scrollfix] correctBy -671.1 at 963.1  →  px 963 → 292
```

- 「校正」由 **`flutter_staggered_grid_view 0.7.0` 的 `RenderSliverMasonryGrid.performLayout`** 抛出：滑到分组边界时部分列的 `scrollOffsets` 仍大于传入的 `scrollOffset`，`insertAndLayoutLeadingChild` 返回 null，触发「ran out of children before reaching the scroll offset」分支：
  `geometry = SliverGeometry(scrollOffsetCorrection: -scrollOffset)`，把整页滚动位置往回拽了 600~700px。

## 修复

- 新番表、月份列表、骨架屏全部退回等高 **`SliverGrid`**（`SliverGridDelegateWithExtentAndRatio`，`childAspectRatio: 0.75`、`mainAxisExtent: 46`）。
- 删除 `flutter_staggered_grid_view` 在 bangumi 页的引用（其它页面如动态瀑布流仍保留该依赖，未改动）。
- `BangumiCardV` 保持原样式（封面 tag、评分/集数角标、两行标题），标题两行 + 上下 10dp 内边距 = 41.2dp，行高 46dp 不溢出。

## 清理

- Flutter SDK 临时插桩（`scroll_position.dart` / `viewport.dart`）已 `git checkout` 还原。
- pub cache 的 `sliver_masonry_grid.dart` 打印已从 `.bak` 还原。
- `lib/pages/bangumi/view.dart` 中的临时 `[bgm]` 日志与 `NotificationListener` 已移除。
