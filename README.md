# imagrove.github.io

GitHub 组织 `imagrove` 的组织级 Pages 站点，现为**纯重定向跳板**，无实质内容。

## 现状（2026-11-16 核对）

- 唯一功能：`index.html` 用 meta refresh 立即跳转到 `https://embody.imagrove.com/#manifesto`
- 全部文件仅 3 个：`index.html`（10 行重定向页）、`.github/workflows/deploy.yml`（Pages 部署流水线）、本 README
- 线上已验证跳转有效
- 无 DNS 记录、无 GA4、无构建依赖，GitHub Pages 免费托管，维护成本为零

## 历史

- 2026-05-23：建站，原承载独立的 "Imagrove Manifesto"（数字-物理协同宣言）页面
- 2026-05-24：宣言内容合并进 Embody 站（现位于 `embody.imagrove.com/whitepaper.html#manifesto`，中英文版均有），本仓库改为重定向，此后无改动

## 台账登记位置

- `社媒独立站工作区/README_系统说明与资产清单.md` 资产总表：标注 *(Redirect to Embody)*
- `Imagrove/80_站点矩阵数据与档案/80_2610212058_GA4追踪码与站点核对.md`：标注「无 GA，重定向至 embody，无需纳管」

## 处置结论

保留现状。剩余价值仅为 URL 入口兜底：从 GitHub 组织页、旧宣言链接进来的访问会被接住并送到 Embody；删除则该 URL 变 404。

若未来决定清理，删除前须完成：

1. 确认 GitHub 组织主页 Website 字段及外部平台无指向 `imagrove.github.io` 的链接（工作区内除上述两份台账外无其它引用，2026-11-16 grep 核对）
2. 删除仓库或关闭 Pages 后，同步更新上述两份台账，保持 SSOT 一致