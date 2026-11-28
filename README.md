# rwr-ct3d

《Running With Rifles》少女前线 **Castling MOD（GFL Castling）** 的 3D 体素预览页面。

**在线地址：<https://wanghehao116.github.io/rwr-ct3d/>**

## 页面

| 文件 | 内容 |
|---|---|
| `index.html` | 入口，两个卡片 |
| `weapon3d.html` | 武器 3D 预览 · 386 把，可切皮肤 / 改造（MOD3）/ 模式，支持编号与中文名搜索 |
| `enemy3d.html` | 敌人 3D 预览 · 92 单位，含多武器变体，可切外观渲染与游戏比例 |

三个页面都是**单文件**：模型数据、贴图、渲染器全部内联，下载后双击即可离线查看，不需要服务器。

## 数据从哪来

由 MOD 内的 `merged_weapon.weapon`、角色模型 XML 解析为体素坐标后打包成 PNG 图集，页面在浏览器里用 WebGL2 逐帧还原蒙皮矩阵。
模型与动作按 MOD 资源还原，仅供参考，不一定完全符合游戏内表现。

## 许可与署名

素材版权归 **GFL Castling MOD 制作组** 所有，依 **CC BY-NC-ND 4.0** 使用。详见 [NOTICE.md](NOTICE.md)。

- 非官方页面，与 MOD 作者无隶属关系
- 仅作非商业用途：无广告、无收费、不提供原始素材下载

## 反馈

预览与本页不符、或 MOD 作者对本页面有异议，请开 Issue，会尽快处理。
