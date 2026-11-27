# 知往念念社

适用于 GitHub Pages 的静态历史文章网站。首页示例文章可删除或改写。

## 发布到 GitHub Pages

1. 在 GitHub 新建公开仓库，将本目录的所有文件上传到仓库根目录。
2. 在仓库 Settings → Pages 中，选择从分支部署，选择 `main` 分支和 `/ (root)`，保存。
3. 等待部署完成，Pages 设置页面会显示网址，通常是 `https://用户名.github.io/仓库名/`。
4. 搜索引擎发现网站可能需要时间，无法保证收录时间或全球所有网络均可访问。

## 添加分区和文章

编辑 `content.js`。`sections` 列表中的每一项是一个分区，`children` 是子分区名称；每个分区的 `id` 必须唯一。可参照已有项目添加或修改。

在 `articles` 中添加文章：

```js
{id:'unique-id', section:'china', subcategory:'秦汉', title:'文章标题', date:'2026-11-27', tag:'历史随笔', summary:'文章简介', body:`<p>文章正文。</p><img src="images/example.jpg" alt="图片说明"><p>更多文字。</p>`},
```

`id` 必须唯一且发布后尽量不要更改；`section` 填分区的 id；`subcategory` 填该分区已有的子分区名称。正文使用 HTML，图片可放入 `images` 文件夹并使用相对路径。注意正文只应由可信的站点维护者编辑，不要直接粘贴不可信的 HTML。修改文件后提交到 GitHub，网站会重新部署。

## 开启留言与点赞

本站使用 Giscus，文章阅读无需登录；留言与点赞需要 GitHub 账号。留言和表情反应公开保存在仓库的 GitHub Discussions 中。

1. 仓库须为公开仓库，在 Settings → General → Features 启用 Discussions。
2. 给仓库安装 Giscus GitHub App： https://github.com/apps/giscus 。
3. 打开 https://giscus.app/zh-CN ，输入 `用户名/仓库名`，选择一个 Discussions 分类，完成配置。
4. 将生成代码里的 `data-repo`、`data-repo-id`、`data-category`、`data-category-id` 分别填入 `content.js` 中的 `giscus` 配置。提交更改。
5. 打开文章验证评论框与点赞表情。文章使用稳定的文章 id 对应讨论，请不要随意更改 id。

在以上设置完成前，网站会明确显示评论和点赞正在准备中。
