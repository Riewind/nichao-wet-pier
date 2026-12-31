# 断势 · 破晓
角色逐帧动画由 LuizMelo 发布，CC0 1.0。
- [Martial Hero](https://luizmelo.itch.io/martial-hero) · assets/hero
- [Martial Hero 2](https://luizmelo.itch.io/martial-hero-2) · assets/foe
- PNG 取自 [Chris Courses 教程中收录的两套素材](https://github.com/chriscourses/fighting-game/tree/e39c1c59ac5b133468da25ee2251f8062416ebdc/img)，受击文件改名 Hurt。未使用其游戏代码。

[Kenney Particle Pack](https://kenney.nl/assets/particle-pack) · CC0 1.0。取自 [Godot 资源包](https://github.com/Calinou/kenney-particle-pack/tree/ab7086639ee73be31abd87feb21bf1402d4e8144)，见 assets/Kenney.txt。
[CC0 条款](https://creativecommons.org/publicdomain/zero/1.0/)
其余场景、战斗程序和音效来自本项目及《断势》原型。

# 像素版
- [Fusion Pixel Font](https://github.com/TakWolf/fusion-pixel-font/releases/tag/2026.11.10) 12px 简中等宽字体，随附原始 OFL 及上游许可，见 assets/font。
- 战斗音效来自 OpenAI Sound 生成的五段独立声音素材，经裁切、分层和混音。金红预警和背景音乐保留原型设计。外部音效库仅作选材参考。
- 画面由 stage.gd 在像素网格上绘制，角色与场景使用相同像素单位，中文界面使用双倍分辨率网格。
交锋版继续使用上述 CC0 角色素材。举刀、扫刀、交刃、拨刀、反击和架刀回震使用本项目编写的程序动画。
刃光版新增程序合成的金属鸣响 bell.wav 和双鼓 drums.wav，用于黄光与红光预警。
试锋版围绕 Martial Hero 2 的 CC0 待机和两套攻击重排黄刀。heavy.gd 结合原画、补绘和逐帧时序生成动作。
弧光版沿用 LuizMelo 的 CC0 面具和原角色设计。夜枭黄刀由弧光工坊 motion.py 生成三维姿势数据，再由 forge_arc.gd 在原生像素网格绘制身体、刀具与飘带。
听风版沿用弧光的 CC0 面具和像素画法。普通刀、红刀和连击由听风工坊/motion.py 编排，经 forge_arc.gd 输出。
破空版的拔刀剑气 rift.wav 由 make_rift.py 合成。黄刀弹反沿用普通交刃声，提高 2 dB。
交刃版在 LuizMelo 的 CC0 角色基础上重绘孤行黄刀交锋的全身关键姿势。
渡夜关卡沿用 LuizMelo 发布的 Martial Hero 2（CC0）攻击原帧和白色刀弧。pass_enemy.gd 在角色像素网格上改色并绘制斗笠、角冠和飘带。

## 破晓
六处新场景由 winter.gd 在像素网格上绘制。飞鸢、铁卫和霜侯沿用原素材改绘。绛影和无明以 Martial Hero 为基础换装。孤行白刀交锋姿势由 draw_gold_poses.py 绘制。游戏使用 Godot Engine，见 https://godotengine.org/license/ 。

## 交锋录
铁卫和霜侯的长枪、甲胄、头盔和动作由 draw_spearman.py 绘制。使用独立的 Pike 和 Marshal 图集。听锋版战斗鼓点由 make_beats.py 合成。

## 回锋 · 试刃
Pierce、Return、BreakGold 使用 Martial Hero 的 CC0 基础动作及项目补绘，武器、衣摆与刀光按同一像素网格离线绘制。敌人换色和光罩预先生成。

## 烛龙 · 赤甲版
焚月台将军、双手重刀与刀光为本项目原创像素图集。Dragon.png、DragonEdge.png 由回锋工坊/烛龙/forge.gd 离线生成。参考 Pedro Medeiros 的蓄势设计文章 https://www.patreon.com/saint11/posts/quick-tip-6877216 ，未引入外部角色图像。
烛龙三叠斩新增 23 格原创动作。招式节奏参考图文攻略中的左右连斩与过顶终结，未移植外部游戏素材。https://www.gamepressure.com/nioh-2/magara-naotaka/z1d16f 与 https://gamewith.net/sekiro/article/show/8630

## 太刀交锋（本地试作）

主角、服装、武器、怪物 71 和部分火花来自用户提供的 dnf2d参考素材。未核实公开分发许可，仅作本地测试。太刀按包内造型选配。金属撞击的混音源assets/steel.wav 使用 Kenney Impact Sounds 的 impactMetal_light_003.ogg（CC0 1.0），采用 [jinglescript 整理版 metal-clang.wav](https://github.com/receptron/jinglescript/blob/main/samples/sfx/SOURCES.md)，叠加本项目挥砍与剑气音效。

烛龙音效试玩：红黄预警与精准接刀由回锋工坊/烛龙/音效/forge_clang.py 从项目已有音效剪辑混合。上一版生成脚本保留在回锋工坊/鬼剑士/危音.py。

绛影换装使用用户提供的 DNF 怪物序列帧中的「怪物 (32)」，按现有围攻与绕后招式剪辑原帧。

飞鸢和紫衣换装分别从用户提供的 DNF「怪物 (2)」与「怪物 (82)」剪辑。飞鸢换色以沿用原来的青色识别。

铁卫与霜侯分别使用用户提供 DNF「怪物 (20)」「怪物 (70)」动作。霜侯的身体与长柄弯刃按原帧合成并调整甲胄配色。

备选青笠、赤笠、无明造型与火浪、霜刃分别剪辑自用户提供的「人形-怪5」「怪物 (4)」「怪物 (86)」「龙宝宝-红」「怪物 (70)」。


## 场景音频补充

标题器乐主题、雨渡 / 雪关 / 破晓环境声、脚步与确认音由 OpenAI Sound 生成。原档及配套文件保存在回锋工坊/音频原档。RainFlow/prepare_audio.py 负责循环接缝、电平匹配和短音裁切。菜单导航沿用项目原有 rift.wav。原有战斗音效和关卡配乐继续保留。
