# 网格格式转换

一个无需安装、无需后端的单页网格转换工具，可在浏览器本机完成文件读取与转换。

## 支持格式

- 3DMine 2011 二进制 `AcDbFace` 三角网 `.3dm` → GOCAD TSurf `.ts`
- GOCAD TSurf `.ts` → 3DMine 2011 二进制 `AcDbFace` 三角网 `.3dm`
- Wavefront `.obj` → GOCAD TSurf `.ts` 或 3DMine `.3dm`

TSurf 支持 `VRTX`、`PVRTX`、`TRGL`、多个 `TFACE` 段和一个文件中连续保存的多个具名 TSurf 模型。不同 `TFACE` 中可重复使用顶点编号，转换时会映射为连续索引。多个 TSurf 转为 3DM 时，每个模型单独保存为同名 `.3dm`，并下载为 ZIP。3DMine 目前只确认能读取单个 `AcDbFace`；合并成同一个多对象 `.3dm` 需要有效的原生层级样本。OBJ 输入需要是三角网；四边形或多边形应先在源软件中三角化。

转换保留顶点坐标、三角面连接关系和模型名称。材质、纹理、颜色、法向量及其他属性不写入目标文件。3DMine `.3dm` 目前仅支持经样本确认的 2011 单个 `AcDbFace` 网格结构；其他版本或对象类型可能无法转换。

## 本机使用

下载或克隆仓库后，用新版 Chrome、Edge 或 Firefox 打开 `index.html`。也可以双击该文件。选择或拖入 `.3dm`、`.ts` 或 `.obj` 文件，确认输出格式，再点击“转换并下载”。

页面不上传模型，也不依赖外部脚本、字体、服务或第三方库。大文件会占用浏览器内存，建议关闭其他占用较大的页面后再转换。

## 部署到 GitHub Pages

仓库已附带 GitHub Actions 工作流：推送到 `main` 后自动发布静态页面。

1. 将本仓库推送到 GitHub。
2. 打开仓库 **Settings → Pages**。
3. 在 **Build and deployment → Source** 中选择 **GitHub Actions**。
4. 推送一次 `main` 分支，或在 **Actions** 页面手动运行 **Deploy to GitHub Pages**。
5. 等待工作流完成。网站地址为 `https://p2ming.github.io/Mesh-Converter/`。

之后每次推送到 `main` 都会自动更新页面。部署只发布本仓库中的静态文件，转换仍在访问者自己的浏览器中运行。

## 项目文件

- `index.html`：页面、样式和转换代码都在此单文件中。
- `.github/workflows/pages.yml`：GitHub Pages 自动部署工作流。
- `.gitignore`：屏蔽常见模型数据格式和测试数据目录。
