# qoder-docs

`qoder-docs/` 目录包含对 `https://docs.qoder.com/` 的 1:1 静态镜像源码快照（HTML/CSS/JS/字体与静态资源）。

## 本地预览

在仓库根目录执行：

```bash
python3 -m http.server 8000 --directory qoder-docs
```

浏览器访问：

- `http://127.0.0.1:8000/`

## 说明

- 页面中少量 `qoder://` 自定义协议链接是客户端深链（非网页静态资源），保留原始行为。
- 页面中外部站点链接（如 GitHub、YouTube）保持线上地址，用于还原原站跳转行为。
