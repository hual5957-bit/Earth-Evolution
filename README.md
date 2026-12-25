# Earth-Evolution

XiaoHua&KeKe

《地球演化史》纪录片开源科学素材与元数据仓库。普通 Git 正文仅收录小型元数据与验收文档；图片原图及科学数据集统一通过 [GitHub Releases](https://github.com/hual5957-bit/Earth-Evolution/releases) 发布。

## B0 寒武纪样片（已终审验收并发布）

- **Release 标签**：[`assets-b0`](https://github.com/hual5957-bit/Earth-Evolution/releases/tag/assets-b0)
- **附件**：[`assets_b0.zip`](https://github.com/hual5957-bit/Earth-Evolution/releases/download/assets-b0/assets_b0.zip)
- **附件大小**：`379,810,719` bytes（约 `362.22 MiB` / `0.3537 GiB`）
- **附件 SHA-256**：`61ace0aa8da57e52da8ba22029b5d1590f730b9ba560e7139c29ef5c7de2459a`
- **素材覆盖**：需求 43 个编号（其中 23 个“必须”）；最终交付 **42 个编号 / 48 张图片**；必须项完成率 **23/23（100%）**；数据集完成率 **3/3（100%，D01 / D02 / D12）**。
- **原始验收脚本结果**：使用未修改的原始 `check_assets.py --batch B0` 验收通过，退出码 **0**（`需要 43 张，可用 42 张，缺口 1 张（其中必须 0 张）`，0 错误，9 条分辨率提醒）。
- **唯一缺口**：可选条目 `E10-11-F05`（*Saccorhytus coronarius* 皱囊动物 SEM），因无明确允许公开再分发的开放许可原图而按规范留空。

### B0 文档清单

- [`B0/manifest.csv`](B0/manifest.csv) — 48 张入选图片 + 1 个可选缺口的完整来源、作者、机构、许可、分辨率与科学核查结论
- [`B0/验收报告.txt`](B0/验收报告.txt) — 原始 `check_assets.py` 验收输出
- [`B0/缺口清单.csv`](B0/缺口清单.csv) — 剩余缺口记录（仅可选 `E10-11-F05`）
- [`B0/片尾署名.txt`](B0/片尾署名.txt) — 按原始验收脚本生成的逐项署名表

### 数据集概览（随 Release 附件发布）

- **D01**：Scotese & Wright (2018) PALEOMAP PaleoDEM（Zenodo 5460860，CC BY 4.0）— 0.1° NetCDF-4（已核实 **109 个有效时间片**，排除压缩包内 2 个 `__MACOSX/._*` 元数据条目，保留原始压缩包 MD5 不变）及 1° CSV（109 个时间片）。
- **D02**：Merdith 等 (2021) 板块重建模型 v1.2.4（Zenodo 13635864，CC BY 4.0）— 15 个完整 GPlates 文件。
- **D12**：ICS 国际年代地层表 2026/06（CC BY 4.0）— 仅公开发布官方 RDF（`chart.ttl`，固定提交 `6c565a046be6b2e8e9a9a7c59251e8c4991bd1af`）及提取的 178 单元 RGB 色值表；未单独标明再分发条款的静态 PDF 已从公开发布包中移除。

### 授权与使用注意事项

- 本批次图片与数据全部为经核实的开放许可（CC0 / Public Domain / CC BY 2.0 / 2.5 / 4.0 / CC BY-SA 2.5 / 3.0 / 4.0），**无生成式 AI 图片、无 AI 放大、无 ND/NC 许可、无未确认底层版权的博物馆立体展陈或新闻配图**。
- 含 **CC BY-SA** 许可的图片在 `B0/manifest.csv` 与 `B0/片尾署名.txt` 中已明确标注；成片若使用相关图片，需评估相同方式共享（ShareAlike）条款对成片分发的影响。
- 跨时代/替代标注提示：`E10-05-F03` 为中泥盆世三叶虫裂列型复眼（跨时代对比，须标注“泥盆纪”）；`E10-13-F01` 按清单允许替代方案采用经核实 CC BY 4.0 的清江生物群（约 5.18 亿年前，寒武纪第 3 期）*Isoxys minor* 软躯体与孵卵化石图（须明确标注清江生物群及时代，不可误标为花垣生物群）；`E10-09-F04`（可选）采用同属新种 *Collinsium papillatum* 替代；`E10-11-F06` *Nectocaris* 已记录 2010 头足类与 2025 毛颚动物双假说；所有科学复原图须角标“科学复原”，`E10-01-P02` 须角标“现代类比”，`E10-09-D03` 须角标“已被推翻的旧复原”。
