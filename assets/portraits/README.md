# 出镜小像库（portraits）

单词短视频所有出镜角色的参考小像集中留底。**新收到的小像先入本库再用于视频**；原件不覆盖、不丢失；后续每期出镜角色一律从这套已存档小像按指定复用，不做全自由 AI 生成。

- 本地库目录：`english-words-video/assets/portraits/`
- 桌面副本：`桌面\出镜小像库\`
- 作品集仓库底档（G2/G3）：`C:\Users\Lenovo\Desktop\Github\rainyland.github.io\images\`
- 云主机工程留底：`/home/user/Doubao/chats/38458170255055106/<episode>_video/assets/`

## 角色编号与轮换

- 女主人物轮换队列：**G1 → G3 → G2 → G4 → 循环**；B1 男生按剧情需要客串。
- **21 期主人物：G3（旗袍立像，尚未出镜过）**。
- 编号只用于轮换与清单登记；文件名保持不改，避免断既有工程引用。

## 形象清单

| 编号 | 文件名 | 形象特征 | MD5（前12位） | 大小 / 格式 | 出镜记录 | 同源 / 底档位置 |
|---|---|---|---|---|---|---|
| G1 | `portrait_patient_old.jpg` | 黑盘发、灰针织衫、豹纹丝巾、黑裙（旧锚点） | `2bb7eb06523d` | 46522B / JPG | 早期固定主人物；20 welfare 病人 | 云主机 17 个工程 `assets/ref_person.jpg` 同源 |
| G2 | `portrait_student_v3.jpg` | 棕色编发半扎、挂脖高领灰白不规则垂坠长裙、浅色鞋、右侧空白对话气泡 | `978a12aed917` | 1029485B / JPG | 20 welfare 学生 | 作品集仓库 `images/ref_person_v3.jpg` 同源底档；本期 `video_20/assets/ref_student.png` 为同源不同导出 |
| G3 | `portrait_qipao_v4.jpg` | 棕色低发髻（发簪）、藏青暗花无袖旗袍、玉镯、灰蓝方扣鞋、右侧气泡 | `ca49803e54e2` | 1136300B / JPG | 未出镜；**21 期主人物** | 作品集仓库 `images/ref_person_v4.jpg` 同源底档 |
| G4 | `portrait_doctor_lace.png` | 黑框眼镜、棕色短卷发、白色蕾丝长袖长裙、米色短靴 | `1891c6642756` | 1364268B / PNG | 20 welfare 医生 | 本期 `video_20/assets/ref_doctor.png`；云主机 welfare 工程同源 |
| B1 | `portrait_boy_whereas_v2.png` | 男生插画风立绘：黑短发、黑条纹翻领/袖口短袖、白阔腿裤、黑白板鞋、右侧空白气泡 | `70f0c11c13bb` | 1916319B / PNG（1330×1773） | 19 whereas 男生 | 以真人照为形象参考、G2 立绘画风参考，Seedream 5.5 生成 |
| 原型照 | `portrait_boy_whereas.webp`（仓库）/ `.jpg`（桌面预览） | 【真人参考照，非立绘】男生夜景坐姿照片（B1 原型） | `e53100c5ca3e` | 214478B / WebP（1440×1920） | 19 whereas 男生原型 | 云主机 `whereas_video/assets/ref_boy.jpg` 原件；桌面 JPG 预览版 263328B |

## 归档规则

1. 每期视频基底人物必须使用本库对应小像作参考；用户指定哪张就复用哪张，不擅自换形象。
2. 新小像收到后：先按 `portrait_<角色>_<版本>.<ext>` 命名存入本目录，补登本清单（编号 / 特征 / MD5 / 来源 / 出镜期），再用于生成。
3. G2、G3 的线上底档在作品集仓库，本目录保留本地出镜用副本，不删除仓库原件。
4. 道具、随身物等用户自有素材也尽量入库存底，减少全自由 AI 生成。
5. 校验：入库件 MD5 与原件一致；格式以文件头为准（B1 立绘为 PNG；真人照原型为 WebP，曾误用 .jpg 扩展名）。
