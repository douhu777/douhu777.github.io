# 代表作展示栏维护

主页右侧的 Research Highlights 由 `_data/research_highlights.yml` 管理。

1. 将新图片放入 `images/research/`。
2. 在数据文件末尾添加一个条目。必填字段是 `title`、`image`、`alt`；`journal`、`paper_url`、`summary`、`topics` 和 `details` 均可省略。仅展示照片时无需填写论文链接。
3. 提交到 `main`，由 GitHub Pages 按现有流程构建发布。

```yaml
- title: "Your next paper or photograph"
  journal: "Journal name"
  image: "/images/research/your-image.png"
  alt: "A useful description of the image"
  paper_url: "https://doi.org/your-doi"
  summary: "A short description."
```

宽度达到 1200px 时，展示栏位于正文右侧，随页面停留并独立竖向滚动；较窄屏幕使用普通页面滚动。点击图片可放大，按 Esc 或点击关闭按钮退出。不支持 dialog 或禁用 JavaScript 时，图片链接仍可直接打开原图。

示例图片为作者提供的 β-SiC 涂层论文图，DOI 与原有论文列表一致。内容说明只概括所提供的图示，未添加未经核实的性能数值。
