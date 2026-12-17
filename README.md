# my-docs

《开源软件开发》实验七：使用 MkDocs 编写技术文档，并通过 GitHub Actions 自动构建、部署到 GitHub Pages。

## 项目结构

```
my-docs/
├── docs/                  # Markdown 文档源文件
│   ├── index.md           # 首页
│   ├── about.md           # 关于本项目
│   ├── guide.md           # 使用指南
│   └── api.md             # API 参考
├── .github/workflows/
│   └── deploy.yml         # GitHub Actions 自动部署工作流
├── mkdocs.yml             # MkDocs 站点配置
└── README.md
```

## 网站地址

部署后的网站访问地址：https://tbs472.github.io/my-docs/

## 本地预览（可选）

```bash
python -m pip install mkdocs-material
mkdocs serve
```
