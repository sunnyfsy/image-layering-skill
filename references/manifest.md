# JSON Bridge 数据约定

在阶段 2 写 manifest 或实现合成脚本时读取。本约定是 Python 与 Node.js 之间的任务数据格式，不是 `ag-psd` 等库的接口；合成器须把字段映射到实际库支持的 PSD 属性。

## 坐标、路径与顺序

- 使用 UTF-8 JSON，直接保存 Unicode 原文。顶层 `schema_version` 为 `1`。
- `canvas.width`、`canvas.height` 为原图像素尺寸；`grid_name` 保存网格或主画布名称，`resolution_ppi` 为实际输出分辨率元数据。
- `layers` 按从底到顶排序，ID 唯一。所有位置与尺寸使用原画布像素绝对值，左上角为原点。
- `bounds` 描述实际图层像素的放置范围。整幅 PNG 使用 `{x:0,y:0,width:W,height:H}`；若为存储而裁边，必须保留对应偏移。
- `target_bounds` 记录规划时目标在原图中的外接范围，用于检查漂移；它不替代图层实际放置范围。
- 图片、SVG、字体路径都相对 manifest 所在目录解析，或显式存为绝对路径。所有路径通过文件传递，不经 Shell 拼接。
- 原图路径只作核对依据，不自动变成覆盖重建图层的可见层。输出路径使用新文件，不覆盖用户已有文件。

## 最小示例

以下数值和文本只是示例。实际任务必须读取原图并填写真实值；不要直接使用示例字体而声称匹配原图。

```json
{
  "schema_version": 1,
  "source_image": "source.png",
  "output_psd": "result.psd",
  "canvas": {
    "width": 1200,
    "height": 1600,
    "resolution_ppi": 72,
    "grid_name": "主画布"
  },
  "svg_file": "work/text.svg",
  "layers": [
    {
      "id": "background",
      "kind": "raster",
      "name": "完整背景",
      "image_path": "work/background.png",
      "bounds": {"x": 0, "y": 0, "width": 1200, "height": 1600},
      "visible": true,
      "opacity": 1
    },
    {
      "id": "subject",
      "kind": "raster",
      "name": "产品主体",
      "image_path": "work/subject-alpha.png",
      "bounds": {"x": 0, "y": 0, "width": 1200, "height": 1600},
      "target_bounds": {"x": 260, "y": 480, "width": 680, "height": 880},
      "visible": true,
      "opacity": 1
    },
    {
      "id": "text-001",
      "kind": "text",
      "name": "文字 主标题 夏日上新",
      "text": "夏日上新",
      "svg_text_id": "text-001",
      "bounds": {"x": 160, "y": 120, "width": 880, "height": 110},
      "baseline": {"x": 600, "y": 204},
      "font": {"family": "Microsoft YaHei", "postscript_name": "MicrosoftYaHei", "size_px": 72, "weight": 400},
      "color_rgba": [24, 24, 24, 255],
      "tracking_px": 0,
      "line_height_px": 100,
      "alignment": "center",
      "direction": "ltr",
      "rotation_degrees": 0,
      "visible": true,
      "opacity": 1
    }
  ]
}
```

## 文字与 Type Layer 的映射

- `text` 必须是这一行的原文。SVG 使用同一个 `id`、原文及排版数据；可用 `<title>` 存储对应中文图层名。将原文写入 XML 时使用正规的转义，避免 `&`、`<` 等破坏 SVG。
- `baseline` 是实际文本基线锚点，不是文字框左上角。根据 `alignment` 区分左、中、右锚点，避免将中心坐标再次当成左边界。
- `size_px`、`tracking_px` 等统一以像素记录。合成库若使用点、千分之一 em 或变换矩阵，必须显式换算；字体大小的点值为 `size_px × 72 / resolution_ppi`。
- `direction` 记录阅读方向；竖排需另记录真实 writing mode，不把竖排字形简单视为整行旋转。旋转应记录锚点和真实变换，不能只旋转栅格缓存。
- 如单行存在混合字体或颜色，可增加按字符区间描述的 `runs`。只有实际需要时才增加，不把普通单行也拆成大量图层。
- 合成器必须写入可编辑文字内容及相应 PSD 文本描述数据。导入 SVG 图片、转轮廓或只放栅格缓存，均不能满足要求。
- 没有普通文字时，可省略 `svg_file` 并不创建文字图层；验证时应与原图的无文字事实一致。

## 读写与检查

Python 在 UTF-8 脚本文件中使用：

```python
with open(manifest_path, "w", encoding="utf-8", newline="\n") as stream:
    json.dump(manifest, stream, ensure_ascii=False, indent=2)
```

Node.js 在脚本文件中使用：

```javascript
const manifest = JSON.parse(await fs.readFile(manifestPath, 'utf8'));
```

以上仅演示编码边界，脚本需自行导入模块并接收 ASCII 参数。中文内容放在数据文件中。

合成前检查路径存在、画布有效、ID 唯一、图层范围合理、字体字形覆盖及文本无损。合成后回读 PSD，逐项核对图层内容与文字信息，再检查渲染预览。对字体名称、基线、字距、图层顺序和裁边偏移的映射，不能只验证 JSON 可解析。
