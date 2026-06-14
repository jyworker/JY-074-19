# 为 PiePlot3D 添加环形图模式

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-19

---

**User**

为 PiePlot3D 添加环形图模式。支持配置 innerRadiusRatio（内半径比例，0.0-0.8），中心空心区域可渲染汇总文本标签（如总计数值）。扇区标签支持内外两层定位：inner 模式标签显示在扇区内部，outer 模式通过引线连接到扇区外部。需修改 PiePlot3D 的几何构建逻辑，保持 3D 旋转和鼠标交互的完整性。

**Assistant**

我来帮你为 PiePlot3D 添加环形图模式。首先让我搜索一下相关代码，了解现有的 PiePlot3D 实现结构。

现在让我读取关键文件的完整内容，了解现有的实现细节。


让我进一步查看标签绘制相关的类和测试文件。



现在我已经充分了解了代码结构，让我创建详细的实现计划。




开始实现！首先在 Object3D.java 中添加环形扇区几何构建方法。



环形扇区几何方法添加完成！现在继续修改 PiePlot3D.java，添加新的属性和方法。




现在在 PiePlot3D.java 中添加新属性的 getter 和 setter 方法。我需要在合适的位置插入它们。





现在添加 sectionLabelPosition 和中心标签相关的 getter/setter 方法。






好的，新属性和 getter/setter 添加完成！现在修改 `compose()` 方法（第 3 步）和 `getLabelFaces()` 方法（第 4 步）。






现在修改 `compose()` 方法和 `getLabelFaces()` 方法。先让我查看一下当前这两个方法的位置。







现在修改 `compose()`、`getLabelFaces()`、`equals()` 和 `hashCode()` 方法：









现在更新 `equals()` 和 `hashCode()` 方法，包含新属性。












现在我需要查看 Dot3D 类的结构，然后修改 Chart3D.drawPieLabels() 方法。让我先查找相关的类。





好的，理解了结构！现在修改 Chart3D.drawPieLabels() 方法，支持新的功能。先完成 todo 状态更新。













让我先查看 Chart3D 的 import 部分，确保我们有需要的导入。

















好的，import 已经齐全。现在修改 `drawPieLabels()` 方法。





















现在我需要检查并添加 StandardPieDataset3D 的 import 到 Chart3D.java。



















好的，Chart3D 修改完成！现在更新测试文件，添加新属性的 equals() 测试。




























好的！现在让我编译并验证代码的正确性。先查看项目构建工具。




























好的，这是一个 Maven 项目。让我编译代码并运行测试。



























有编译错误，让我查看一下 StandardPieDataset3D 的 add 方法签名。





























问题是泛型类型问题，让我修复 drawCenterLabel 方法。































编译成功！现在运行测试来验证代码的正确性。
































测试通过！让我再运行 Chart3D 相关的测试，确保没有破坏现有功能。


































让我运行完整的测试套件确保所有功能正常。

































所有测试通过！让我完成最后的任务状态更新。



































所有功能已成功实现！编译和测试全部通过。以下是本次修改的详细总结：

## 实现的功能

### 1. 环形图几何构建 - [Object3D.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-19/src/main/java/org/jfree/chart3d/graphics3d/Object3D.java#L701-L810)

新增 `createPieRingSegment()` 静态方法，构建环形扇区的 3D 几何体，包含：
- 外圆柱面、内圆柱面、顶面、底面、两个闭合侧面
- 完整支持参数：外半径、内半径、偏移半径、高度、起止角度等

### 2. PiePlot3D 新属性和 API - [PiePlot3D.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-19/src/main/java/org/jfree/chart3d/plot/PiePlot3D.java)

**核心新属性：**
| 属性 | 类型 | 说明 |
|------|------|------|
| `innerRadiusRatio` | `double` | 内半径比例（0.0-0.8），0.0 为实心饼图 |
| `sectionLabelPosition` | `SectionLabelPosition` | 枚举：`INNER`（内部标签）/`OUTER`（外部标签+引线） |
| `centerLabelText` | `String` | 中心汇总文本（如 "总计: 1000"） |
| `centerLabelFont` | `Font` | 中心标签字体 |
| `centerLabelColor` | `Color` | 中心标签颜色 |
| `centerLabelGenerator` | `PieLabelGenerator` | 动态生成中心标签（优先于静态文本） |

**关键方法：**
- [compose()](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-19/src/main/java/org/jfree/chart3d/plot/PiePlot3D.java#L598-L629)：根据 `innerRadiusRatio` 自动选择实心或环形扇区构建
- [getLabelFaces()](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-19/src/main/java/org/jfree/chart3d/plot/PiePlot3D.java#L654-L686)：返回内外两层标签定位标记点

### 3. 标签渲染增强 - [Chart3D.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-19/src/main/java/org/jfree/chart3d/Chart3D.java#L1371-L1574)

**drawPieLabels() 方法支持：**
- **INNER 模式**：标签居中显示在扇区内部（使用内外半径中点定位）
- **OUTER 模式**：标签显示在扇区外部，绘制两段引线（从扇区边缘到标签锚点，再向外延伸一小段），根据方向自动左右对齐
- **中心标签渲染**：新增 `drawCenterLabel()` 私有方法，支持静态文本或使用 `PieLabelGenerator` 动态计算总计值

### 4. 测试覆盖 - [PiePlot3DTest.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-19/src/test/java/org/jfree/chart3d/plot/PiePlot3DTest.java#L170-L205)

为所有 7 个新属性添加了 `equals()` 方法测试，确保正确性。

## 使用示例

```java
StandardPieDataset3D<String> dataset = new StandardPieDataset3D<>();
dataset.add("Java", 40.0);
dataset.add("Python", 30.0);
dataset.add("Go", 20.0);
dataset.add("Rust", 10.0);

PiePlot3D plot = new PiePlot3D(dataset);

// 启用环形图模式，内半径 50%
plot.setInnerRadiusRatio(0.5);

// 使用 OUTER 标签模式（带引线）
plot.setSectionLabelPosition(PiePlot3D.SectionLabelPosition.OUTER);

// 中心显示总计文本（静态方式）
plot.setCenterLabelText("总计: 100");
plot.setCenterLabelFont(new Font("Dialog", Font.BOLD, 18));
plot.setCenterLabelColor(Color.DARK_GRAY);

// 或使用生成器动态计算
// plot.setCenterLabelGenerator(new StandardPieLabelGenerator("Total: %.0f"));

Chart3D chart = new Chart3D("编程语言占比", null, plot);
```

**3D 旋转和鼠标交互保持完全兼容**，因为几何构建仍使用标准的 3D 对象接口，标签定位使用与原有逻辑一致的投影机制。

---

