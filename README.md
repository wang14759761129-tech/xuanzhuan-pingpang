# 旋转乒乓 - 乒乓球装备商城 v0.2

线上正式版：https://wang14759761129-tech.github.io/xuanzhuan-pingpang/

GitHub Pages 发布源为 `docs/` 目录，`docs/index.html` 为线上唯一正式版本。

## 功能

- 商品分类与搜索、购物车侧栏
- 商品详情：核心参数、库存状态、发货/售后说明、真实买家秀即将上线
- 购买咨询：物流偏好（顺丰快递 / 普通快递 / 厦门同城自提 / 先咨询客服），不生成订单、不收款、不扣库存
- 3 分钟选拍助手
- 商家后台：新增/编辑/删除/复制商品、草稿/上架/下架、库存调整与低库存预警、按品牌/分类/状态筛选、导入导出 JSON、查看咨询记录
- 移动端与电脑端适配

## 商家后台

- 顾客前台不显示管理入口。
- 在地址栏访问 `index.html#admin`；线上地址为 https://wang14759761129-tech.github.io/xuanzhuan-pingpang/#admin
- 默认密码：`xuanzhuan2026`，可在后台“店铺设置”修改。
- 当前为静态版轻量保护，修改保存在本机浏览器；正式多端同步需接入云端数据库。

## 架构

数据字段、存储键、未来数据库/图片存储/登录/买家秀/顺丰接口的接入点，详见 [ARCHITECTURE.md](ARCHITECTURE.md)。

## 本地使用

下载 `index.html` 双击即可在浏览器中打开；`docs/index.html` 用于 GitHub Pages 正式发布。
