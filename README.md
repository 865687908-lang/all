# all

Skills 集合仓库。

## 已安装的 Skills

| Skill | 简介 | 来源 |
| --- | --- | --- |
| [street-doodle-photo](./street-doodle-photo) | 把用户提供的照片变成「照片 + 街头涂鸦」融合作品，支持 Dark Narrative / Bold Color 两种模式，保留原图比例、构图与人物辨识，并自动生成 1–3 个场景相关的英文手绘招牌字。 | [Lawless1920/street-doodle-photo](https://github.com/Lawless1920/street-doodle-photo)（MIT） |

### 使用 street-doodle-photo

在支持 Skills 的客户端（如 Codex）中加载 `street-doodle-photo/` 目录，附上照片后调用：

```text
$street-doodle-photo
```

未指定模式时会先分析照片并让你选择：

1. **Dark Narrative** — 暗夜、荧光线网、拟人叙事；生成 1 张。
2. **Bold Color** — 大面积红黄青色块、街头海报感；生成 1 张。
3. **Compare Both** — 两种模式各生成 1 张（消耗更多图片生成用量）。
