# Type-Learn · 小鹤双拼/音形练习应用 · 设计方案（定稿）

> 生成日期：2026-12-29 ｜ 状态：**已定稿，待实施**
> 产生方式：多代理研讨（竞品调研 / 领域数据 / 掌握度算法 / 前端架构 四份专项方案 → 首席评审交叉裁决 15 条冲突 → 用户最终确认）
> 本文是实施的唯一依据。实施请从里程碑 M1 开始。

---

## 0. 项目定位与既定决策

- **产品**：中文输入法练习 Web 应用。第一期「小鹤双拼」，第二期「小鹤音形」（双拼 2 码 + 首末字根 2 码 = 4 码定长）。
- **形态**：本地网页应用。数据纯本地（IndexedDB + localStorage），无账号、无网络依赖。运行环境：Linux 桌面（Omarchy/Hyprland）+ Chrome/Chromium。
- **核心差异化**（竞品空白，唯一值得投入的主轴）：
  1. 诊断：练习/测试中识别未掌握的「声母键位/韵母映射/字根/拆字」；
  2. 处方：针对薄弱项自动生成专项练习；
  3. 达标闭环：持续练习直到达到速度/准确率标准（阶段门 + FSRS 复习）。
- **明确不做**：多方案支持、排行榜、成就徽章、云同步、听打模式、PWA（如需桌面窗口，未来用 Tauri 包壳，复用全部前端代码）。

### 用户已确认的决策清单

| 决策点 | 结论 |
|---|---|
| 平台形态 | 网页应用 |
| 练习范围 | 双拼 + 音形分期实施 |
| 达标标准默认值 | 由算法方案给出（见 §4.5 阈值总表），全部可自定义 |
| 数据存储 | 纯本地 IndexedDB，手动导出/导入 JSON 备份 |
| 文章语料 | **C 混合分层**：card/drill 永远自动生成；文章流 = 自写短文 + 公有领域现代白话精选 + 用户导入（正式功能） |
| 音形毕业线 | **Tier 1500**（前 1500 高频字），Tier 3500 为可选扩展 |
| 命名 | 应用名 **Type-Learn**，全程不用「鹤」字品牌词；方案页注明「适用于小鹤双拼/小鹤音形（flypy.cc），非官方工具」 |

---

## 1. 竞品调研结论（方向依据）

### 1.1 现状
- 小鹤官方（flypy.cc，flypy.com 为旧站）只有「查形」「拆分学习」两个静态查询页，**没有任何练习器**。
- 双拼入门工具已饱和：Shuang（1.4k star）、纸砚双拼、z1803406304/shuangpin-practice、并击等。纯双拼出题器没有再做一遍的价值。
- 音形练习只有「查询式」（官方/xhup 小程序）和「提示式」（ulpb.app）两种弱形态。
- **「逐键+逐字根诊断 → 处方专项 → 阈值达标 → SRS 排程复习」的完整闭环，在可查证的公开工具中均不存在。**

### 1.2 借鉴机制（5 条）
1. **keybr**：置信度逐键解锁 + 错误加权出题；必须修掉其卡死缺陷（阈值下限、降阶两次后放弃排回、课程门永不锁死自由练习）。
2. **monkeytype**：结果页一键「只练错字/慢字」，按错误加权生成下一轮。
3. **typing.com**：Top Problem Keys 持续追踪 + 针对薄弱键动态生成练习文本。
4. **跟打器三元指标**：速度 = 击键 ÷ 码长 × 60 × (1−回改率)。诊断分离：**击键低=肌肉记忆问题（练键位）、码长高=拆字犹豫（练字根）、回改高=验证习惯**。
5. **虎码式过关阈值**：字根/键位练习达到设定分值才解锁下一阶段（带兜底，见 §4.6）。

### 1.3 速度分级参考（跟打圈通行标准）
| 级别 | 字/分 | 说明 |
|---|---|---|
| 入门 | 30–40 | 学手/入门通过 |
| 办公 | 50–69 | 盲打流畅，满足办公 |
| 熟练（文字工作者） | 70–99 | 熟练区间 |
| 专业录入 | 100–139 | 法院书记员/专业录入 |
| 专业速录 | 140+ | 速录师 |

音形推断标准：入门 = 常用字 4 码正确率 ≥90% 且平均码长 ≤3；熟练 = 文章 60–80 字/分、码长趋近理想码长。

### 1.4 License 结论（重要）
- **不存在可自由再分发的小鹤音形全量官方码表**：官方多多码表闭源禁反编译；amorphobia/openfly 词库 BY-NC 且停更（v10.9z）；ITX-Snowhare/flypy-codetable 无许可证。
- 安全路径（z18-practice 已示范）：**键位映射（事实性内容）自建编码器 + MIT 开源底料生成练习数据，官方码表仅开发期校验、永不随包分发**。

---

## 2. 领域数据规则（已联网核实官方来源）

来源：官方《小鹤入门》（kancloud.cn/flypy/xhrm）、官网 flypy.cc、help.flypy.com、rime 官方方案 double_pinyin_flypy.schema.yaml、zerovip 8105 字全码统计、官方查形工具（react.xhup.club），三方键位站交叉验证一致。

### 2.1 双拼规则

**声母键位**（22 个，含 3 个特殊映射）：
```
b p m f d t n l g k h j q x r z c s y w  → 同名键
zh → v    ch → i    sh → u
```

**韵母键位**（34 个规范韵母形式）：
```
a→a  o→o  e→e  i→i  u→u  ü→v
ai→d  ei→w  ao→c  ou→z
an→j  en→f  ang→h  eng→g  er→r
ia→x  ie→p  iao→n  iu→q  ian→m  in→b  iang→l  ing→k  iong→s
ua→x  uo→o  uai→k  ui→v  uan→r  un→y  uang→l
üe→t  üan→r  ün→y
```
一键多韵复用：x=[ia,ua]、s=[ong,iong]、k=[ing,uai]、l=[iang,uang]、r=[uan,üan]、t=[ue,üe]、y=[un,ün]、v=[ui,ü]、o=[o,uo]。

**拼写归一化**：iou→iu、uei→ui、uen→un、üe≡ue；jqxy+u 归一为 ü（ju→jv、jue→jt、jun→jy）；lü/nü→lv/nv、lüe/nüe→lt/nt；y/w 按普通声母（yun→yy、yue→yt）。

**零声母（12 个音节，3 条规则）**：
- 1 字母韵母 → 重复两键：a→aa、o→oo、e→ee
- 2 字母韵母 → 保持全拼：ai ei ao ou an en er
- 3 字母韵母 → 首字母 + 韵母键：ang→ah、eng→eg（含鞥，权威口径 12 个）
- 语料外叹词音节（ê、yo、n、hm/hng 等）不建 item，仅归一化层容错。

**双拼回归测试集（42 条官方示例，CI 硬门禁）**：
```
shuang→ul  pin→pb  xue→xt  zhong→vs  wen→wf  jian→jm  wei→ww  juan→jr  yun→yy
ai→ai  ang→ah  a→aa  e→ee  eng→eg  er→er  chu→iu  zhang→vh  hui→hv  liu→lq
lv→lv  lve→lt  chun→iy  qiong→qs  kuai→kk  jia→jx  hua→hx  tian→tm  shui→uv
bai→bd  ren→rf  feng→fg  bang→bh  kan→kj  ming→mk  guo→go  zou→zz  niang→nl
xiao→xn  zhuang→vl  shi→ui  chi→ii  ri→ri
```

**编码器规格**：`encodeDoublePinyin(syllable) → 2 位小写字母` = 拼写归一 → 声母查表 → 韵母查表 → 零声母查表。音节总表由 pinyin-pro 音节清单 × 规则程序化生成（约 410 个有效音节）。

### 2.2 音形规则

**单字全码 = 双拼 2 码 + 首字根 1 码 + 末字根 1 码，共 4 码**。官方示例：小=xnld、鹤=hedn、音=yblo、形=xkkp、含=hjrk、蓄=xuct。

**字根三分类与定键**：
1. **部件字根**（必记，25 键表见下方 JSON）：基本为偏旁部首，日常称谓定键；象形例外：日/月/目→o「圆的」、彐/山→e「像E」、乂→x「像X」、鱼→a「A像鱼」；硬记：礻衤→p、求→q。
2. **小字字根**：按该字读音声母的双拼键定键（百→b、十→u、重→v、长→i、二→e）。范围以《通用规范汉字表》8105 字为界。判定规则：不再含字/部件者为基本小字；单笔衍生（可链式：十→干→午、十→土→王→主；多隔离区各一笔：十→木、人→火；同区两笔不成：十↛斗；不可相交：月↛用）；含两字则分取（示=二小、兵=丘八）；「日」只向上衍生（日→白→百 ✓，旦/亘/旧 ✗）；开口框（囗匚冂凵勹）开口时才是部件。多音小字永远只取一个音：长→i、重→v。
3. **笔画 6 个**：横A、竖L（含亅）、撇P、点D、折V（含乚𠃍ㄥ）、捺N（含㇏）。

**部件字根 25 键完整表**（构建数据用，UI 自绘示意，不嵌官方图）：
```
a:[鱼]            b:[冖,宀,丷,疒,勹,比左]    c:[艹,廾]           d:[冫,氵,刂,⺈]
e:[阝,卩,彐,山]    f:[扌,龶,寿上,带上,缶]     g:[既左,艮,鬼,革,骨] h:[灬,虍,余下,黑]
i:[彳,亍,虫]       j:[钅,金,龹]              k:[匚,冂,凵,囗,㠯]   l:[耂,立,龙]
m:[朩]            n:[⺧,牜]                 o:[日,月,目]        p:[礻,衤]
q:[犭,求,具上,其上] r:[亻]                   s:[纟,厶,龴,罒]      t:[田]
u:[饣,龵,𠂇,氺,石]  v:[⺮,豸]                 w:[亠,夂,攵,文]     x:[忄,乂,⺍,⺌,⺗]
y:[讠,𧘇,⺶,⺷,羊]  z:[⻊,廴,辶]
```
8 个无 Unicode 字符字根（比左/见下/寿上/带上/既左/余下/具上/其上）以 description+例字存档，UI 用自绘 SVG 渲染。

**小字字根 25 键完整表**（构建数据用）：
```
a:[凹]        b:[百,白,八,卜,匕,卞,不,巴,本,必,丙,半,办]      c:[寸,才,匆,册]
d:[大,丁,刀,歹,刁,东,丹,电,氐]  e:[二,耳,儿,而]  f:[非,方,飞,夫,凡,甫,弗,乏,丰]
g:[广,弓,戈,工,瓜,干,个,甘,丐,果,更,夬]  h:[禾,户,互,乎,火]
i:[川,厂,车,长,叉,尺,丑,臣,成,垂,斥,串,产,出]
j:[巾,几,九,斤,久,巨,己,井,及,夹,甲,臼,韭,戋,柬,击]  k:[口,开,亏]
l:[了,力,乐,来,良,两,里,吏,耒,卵,丽]  m:[木,毛,米,门,马,皿,末,灭,母,民,么,面]
n:[廿,女,牛,鸟,乃,内,农,年]  p:[片,平,爿]  q:[七,千,犬,丘,曲,且,气,乞]
r:[人,入,冉,壬,刃]  s:[三,巳,肃]  t:[土,天,太,屯]
u:[十,尸,士,手,身,水,上,少,术,失,生,世,申,史,升,事,书,束,勺,戍,豕,氏,矢]
v:[止,爪,主,舟,之,正,丈,中,专,朱,州,重,乍]
w:[王,瓦,五,无,万,午,亡,未,乌,韦,勿,为,戊,我,丸,兀]
x:[小,西,心,血,下,夕,乡,戌,习]
y:[又,酉,已,于,义,与,夭,玉,牙,丫,永,尤,也,业,由,央,亚,严,用,幺,禺,臾,尹,禹,夷,弋,聿,雨,曳]
z:[再,自,子]
```
生僻字根注音：戊wù 戌xū 耒lěi 爿pán 豕shǐ 臾yú 聿yù 廿niàn 巳sì 曳yè 夬guài 氐dī。o 键无小字（官方表即如此）。

**拆分规则（4 主规则 + 4 补充条款，官方原文规则化）**：
1. **字取首末**：取首、末两个字根（小字或部件），孰大优先，无则取笔画。字根序≠笔顺序（从首笔开始组字根→剩余首笔画再组→最末；国=囗+玉，囗取走末横；试=讠弋工，末形是工不是点）。
2. **相交不拆**（相接不算相交）：中→只能拆竖竖（vsll）；鹤=点+鸟（hedn）；未不取二、重不取千、里不取甲、子不取了。
3. **插隔不取**：被单笔画插入或结构隔离则不算字根。平=横十；办=力点；金=人横；巫中工不算被插（人是两笔非单笔）。
4. **廴辶优先**：以廴辶为部首的字首码先取（这=辶文、建=廴聿）；部件非部首时不适用（筵=⺮廴、健=亻廴）。⚠️ 第三方「又i优先」系讹传，不采纳。

补充条款：
- 笔画字（单笔画字）无字根可拆，**重复自身笔画码补全四码**：一=yiaa、乙=yivv。⚠️ **不是补 z**（评审已纠正）。
- 单笔画字被用作字根时当笔画解：旦=djoa、亿=yirv。
- 衍生小字作整字拆分时分取「单笔画+衍生前部分」（主=点王、方=点万、玉=王点、王=横土、禾=撇木、朱=撇未、甘=廿横、叉=又点）。
- 繁体字根视同简体：鳥→鸟、馬→马、魚→鱼、車→车、糹→纟、飠→饣、門→门、釒→钅。

**形码回归测试集（190 个官方例字，CI 硬门禁，节选示例）**：
```
湿=uidy(氵业)  例=lird(亻刂)  解=jpdn(⺈牛)  猜=cdqo(犭月)  鞋=xpgt(革土)
球=qqwq(王求)  具=juqb(具上八)  斯=siqj(其上斤)  鹤=hedn(点鸟)  中=vsll(竖竖)
一=yiaa  乙=yivv  旦=djoa  亿=yirv  主=点王  国=囗玉  这=辶文  建=廴聿
```
（完整 190 例清单见领域代理输出，实施时转录为 `fixtures/shape.json`，每次构建必跑。）

### 2.3 简码体系（钉死官方 v10.x 快照）

| 层级 | 规模（现行 v10.x） | 说明 |
|---|---|---|
| 一简字 | 26（f=**发**，非旧版「非」） | q去 w我 e二 r人 t他 y一 u是 i出 o哦 p平 a啊 s三 d的 f发 g个 h和 j就 k可 l了 z在 x小 c才 v这 b不 n你 m没 |
| 二简字 | 447（381 首选 + 66 次选，次选默认关） | ⚠️ 旧版 383，勿混用 |
| 三简字 | 由码表涌现（hed 河；出简让全字如 伸=ufr） | 非独立枚举表 |
| 二简词 | 370（旧版 337，勿混用） | 两字声声 |
| 三简词 | 例：vd知道、yly越来越 | 各字声母 |

**出简让全机制**：已有简码的字若 4 码全码与他字重码 → 让出全码（官方图例 `-`），全码入隐藏分类。`*` = 生僻字&音（字频 5500 后约 500 字）默认不出现。数据层 `official_status` 字段保留 pure / chujian / rare / off_table 语义。

### 2.4 词组规则（纯音码、4 键定长、无形码）
```
二字词   = 首字前两码 + 末字前两码（声韵声韵）    双拼=ulpb
三字词   = 前两字首码 + 末字前两码（声声声韵）    输入法=urfa
四字词   = 四字各取首码                          小鹤音形=xhyx
四字以上 = 前三字首码 + 末字首码                他乡遇故知=txyv
```
词码是字码的**纯函数**，构建期从成员字双拼码生成，词库文件只需存词、读音、频率与官方特例（二简词 370、三简词、三码遗留词 legacy:true 可忽略）。词内多音字按词固定读音（银行=háng），构建期用 jieba + pinyin-pro 标注。

### 2.5 三种练习模式（数据层共用字级编码）
| 模式 | 编码 | 期数 |
|---|---|---|
| 双拼模式 | 2 码/字 | 一期 |
| 音形模式 | 单字全码 4 键 + 词 4 键，有简打简 | 二期 |
| 辅助码模式 | 双拼 2 码 + 形码 2 键（挂接用户） | **v1 完全不做**，数据层 codes[] 已有 mode 维度天然兼容，二期作可选设置项 |

### 2.6 数据结构核心

**字典条目 Schema**（codes[] 多路径数组是全方案的核心资产）：
```json
{
  "char": "鹤", "uid": "u+9e64",
  "readings": [ { "py": "he", "sp": "he", "tone": 2, "primary": true } ],
  "shape": { "strokes": 15, "radical": "鸟" },
  "codes": [
    { "mode": "yx", "kind": "full",   "code": "hedn", "first": "D点", "last": "N鸟",
      "first_radical_id": "rd_d_1", "last_radical_id": "rd_n_1", "official_status": "pure" },
    { "mode": "yx", "kind": "jian3", "code": "hed", "derived_from": "full", "official_status": "designated" },
    { "mode": "sp", "kind": "syllable", "code": "he" }
  ],
  "jianma": { "yj": false, "ej": false, "sj": true },
  "freq": { "rank": 489, "tier": 1, "source": "hanziDB.csv" },
  "official_status": "pure"
}
```

**码位→语义映射**（归因的查表基础）：`{pos:0→声母, 1→韵母, 2→首字根(id), 3→末字根(id)}`；词路径映射到成员字的声母/韵母位（二字词 pos0-1→字1 音码、pos2-3→字2 音码；三字词 pos0→字1 声母、pos1→字2 声母、pos2-3→字3 音码；4+字词每位对应各字声母）。

**路径完备性/候选可模拟性**：每字列出全部可打路径（全码/三简/双拼，附 official_status）；迷你候选模拟器（前缀→按官方规则排序：一简/二简 designated → 全码 pure → 出简让全隐藏 → 生僻隐藏）判定任意上屏合法性。四码打满且唯一 pure 全码→自动上屏；重码时候选（空格首选/分号次选）。

**多音字**：每读音独立 codes[]；单字卡默认考查 primary 读音，用户提交另一读音合法码→判对但标 alt_reading（不入 primary 掌握）；文章练习 token 带上下文读音，标准码唯一化。

**词组归因可分解**：词级错误自动折算到成员字的键位/韵母统计，但不给「字掌握」加分（词中击键≠单字能力），词对象独立维护掌握度。

### 2.7 构建管线与 CI 门禁

```
L1 拼写归一(pinyin-pro) → L2 音码(纯规则，零数据依赖)
→ L3 形码(IDS 拆分树 + 字根键位表 + 拆分规则引擎 + 几何判断 + exceptions.yaml 人工例外字典)
→ L4 简码快照注入(v10.x) → L5 词码生成(字码纯函数) → L6 item/课程派生
→ L7 校验 → 产物 dict.chars.json / dict.words.{tier}.json / dict.radicals.json /
            syllables.json / curriculum.json / NOTICE + LICENSES/*
```

- **IDS 底料**：主底料 = **yi-bai/ids（MIT，已核实）**；makemeahanzi（dictionary=LGPL-3.0+，graphics=Arphic PL）仅构建期交叉校验参考、其数据不分发。例外率 >2% 时切换 makemeahanzi 为主并给发布数据加 LGPL 标注。管线实现底料切换开关与双源 diff 报告。
- **参考数据防火墙**：官方查形数据/zerovip 数据/rime schema 仅开发期使用，存 `refs/`（.gitignore），永不进 git 主干与发布包；CI 扫描发布目录无 refs 内容指纹。
- **CI 硬门禁**：
  1. 42 音码 fixture 通过率 100%（音码错 = 编码器 bug，零容忍）；
  2. 190 形码 fixture 通过率 100%；
  3. 与官方查形 diff：音码一致率 100%、单字全码一致率 ≥99.5%（差异全部落入已记录例外）；
  4. 许可扫描（hanziDB.csv 的 MIT 声称验证、底料 LICENSES.md 自动生成）；
  5. 官方资源「只链接不复制」检查（教程文本/字根图 hash 黑名单）。
- **分层 diff 与人工裁决**：音码→首字根→末字根→全码逐层比对；报告按错误类型聚类（字根选错/字根序错/相交误拆/衍生小字误判）；不可自动修复者逐条人工裁决进 exceptions.yaml（预期 <50 字）。
- **版本漂移**：所有数据带 `schema_version`（含官方简码快照日期）；升级官方版本时重跑管线，diff 报告随版本归档。

---

## 3. 语料策略（用户已确认：C 混合分层）

```
card / drill（单字卡、专项微块）→ 永远自动生成
    出题器 = item池 + 字频^0.5 加权 + 错误加权 + 混淆对干扰项 + 到期复习注入
    生成器基于 jieba 真实词链（非单字乱拼），词组搭配真实、词码练习成立

flow（文章流）→ 内置语料三层：
    ① 自写白话短文（零风险，可按 Tier 字表定向覆盖薄弱字）
    ② 公有领域精选：现代白话散文为主（鲁迅/朱自清/老舍/萧红/郁达夫/徐志摩等，
       作者逝世超 50 年的「原始文本」，频率贴近日常打字）
       + 少量古诗词点缀；构建期 opencc-js 简体化 + pinyin-pro 注音
    ③ 用户导入（正式功能）：粘贴/.txt 导入 → 本地分词注音 → 码表外生字标记可跳过
       → 全程本地处理不联网，内容责任用户自负
```

- 只收原始文本，**整理版/注释版/翻译版一概不收**（整理本另有权利）；内置语料附出处清单。
- 文章素材构建期预处理为 token 格式：每字带上下文读音、分词、预生成编码（`{t:word|char, w, chars:[{c,py,sp,yx_full}], word_code, stats}`）。

---

## 4. 掌握度模型与练习算法

### 4.1 Item 划分（统一枚举 11 项）

`itemType`：`initial | final | zeroinit_rule | zeroinit_syll | contrast | char | word | radical | shape_rule | stroke | jianma`；`scheme`：`sp | yx`。

**原则：item 清单不手工维护，由静态数据构建期自动派生。**

| 期 | itemType | 数量级 | 备注 |
|---|---|---|---|
| 双拼 | initial | 21 | 含 zh/ch/sh 特殊映射（v/i/u） |
| 双拼 | final | ~34 | 一键多韵在 item 层分立（ia/ua 同键但分项），键位课按规范形式分组展示 |
| 双拼 | zeroinit_rule / zeroinit_syll | 3 / 12 | 知识型判例题 |
| 双拼 | contrast | 动态 8~10 | 运行时创建（z↔zh、n↔l、in↔ing、an↔ang、en↔eng、f↔h 等） |
| 双拼 | word | 惰性 200~500 | 高频二字词（声韵声韵 4 码），解锁文章流 |
| 音形 | shape_rule / stroke | 7 / 6 | 拆分规则判例题 / 笔画键 |
| 音形 | radical | ~60~100 | 按字根计，闪卡按 25 键分组 |
| 音形 | char | 惰性 Tier 500/1500/3500 | **itemKey 含读音**：`char:{字}:{读音}`；任一读音 mastered 即字形「已见」（不再重复教学），各读音独立判掌握，仪表盘按字形聚合展示 |
| 音形 | jianma | 407（一简 26 + 二简首选 381；66 次选默认关） | 带 rank 属性 |

双期衔接：音形期的音码就是双拼，`final/initial/contrast` 状态**跨期延续**；char item 冷启动预测掌握度 = min(音节层, 构成字根层)，实测后接管。

### 4.2 双层能力与测量指标

- **rtFirst**（提示出现 → 首键）= 检索时间，测**知识层**（韵母在哪、怎么拆）。
- **IKI**（码内键间间隔）= 运动流畅度，测**肌肉记忆**。
- 处方分离：rtFirst 高→知识问题（重教/检索练习）；IKI 高但 rtFirst 低→肌肉记忆（纯重复）；都达标但准确率低→精度问题（降速练）。
- **rtFirst 只在提示态会话采集**（card/diag/drill 提示模式）；flow 文章流无逐字提示，只产出三元指标+归因。char/word 的 mastered 判据中 rtFirst 取最近一次提示态采样；无近期采样时以 IKI+acc 替代判定。

### 4.3 状态机

```
unseen →(首次遇到/诊断失败)→ learning →(掌握五关全过)→ mastered
unseen ←(诊断发现已会)  learning ←(复习失败/回改降阶重学)← relearn
mastered →(到期 R<0.9)→ review →(复习通过)→ mastered ／ (复习失败)→ relearn
回归探测：flow 中已掌握项 2 连错 或 RT>1.5×目标 → 立即降 review 入处方
```
- 课程可用性维度（locked/unlocked/gated）与记忆状态正交——**门只控制推荐课程推进，永不禁止自由练习**。

### 4.4 掌握五关（learning → mastered，全部同时满足）

| 条件 | 双拼 声母/韵母 | 音形 字根/笔画 | 音形 字 | 依据 |
|---|---|---|---|---|
| 样本 n | ≥20 且跨 ≥2 会话 | 同左 | 同左 | n=20 时 Wilson 下界有效；跨会话防「当天热手假掌握」 |
| 滚动正确率 | ≥95% | ≥95% | ≥90%（进阶升 95%） | 键盘教学共识：提速前 95–98%；>10% 错误固化错误动作 |
| Wilson 90% 单侧下界 | ≥0.85 | ≥0.85 | ≥0.80 | 防小样本走运 |
| 连续正确 | ≥3 次无提示 | 同左 | 同左 | 精密教学连续达标准则；提示级=0 |
| rtFirst P50 | ≤1000ms | ≤1000ms | ≤1500ms | 60 字/分=1 字/秒，检索预算分半 |
| IKI P50 | ≤750ms | ≤800ms | ≤2000ms/字 | 换算表见 §4.5 |
| 无系统性混淆 | 近 10 次无同一混淆对占比 ≥30% | 同左 | 同左 | 混淆未解决标掌握会反复爆雷 |

展示分数（仅供 UI，非判据）：`mastery = 100×(0.55×accScore + 0.35×speedScore + 0.10×stability)`；门控判定永远用硬条件。

### 4.5 换算公式与阈值总表（UI 设置页照此生成，全部可配置）

```
每键时长(ms) = 60000 / (字/分 × 码长)
双拼: 40字/分→750ms/键   60字/分→500ms/键   80字/分→375ms/键
音形: 30字/分×码长3→667ms/键   60字/分×码长3.2→313ms/键
净速度 = 击键(次/分) ÷ 码长 × (1 − 回改率)
```

| 参数 | 默认 | 范围 | 依据 |
|---|---|---|---|
| 掌握准确率 | 95%（音形字 90%） | 85–100% | 键盘教学共识 |
| 掌握样本 | n≥20 跨≥2 会话 | 10–50 | Wilson 下界有效样本 |
| 连续正确 | 3 次无提示 | 2–5 | 精密教学 |
| rtFirst 目标 | 1000ms（音形字 1500ms） | 600–2000 | 检索预算分半 |
| IKI 目标 | 750/800/2000ms | 随速度目标换算 | 公式换算 |
| 阶段门 | 双拼 35 字/分·96%；音形 90%·码长≤3 | 跟分级表 | 跟打圈+音形标准 |
| 阶段文测准确率 | 95 / 97 / 97.5% | 90–99% | clean-run 惯例 |
| 请求保留率 | 0.9 | 0.8–0.95 | FSRS 默认 |
| S0 / 失败衰减 | 3 天 / ×0.4 | — | 程序性技能早期脆后期稳 |
| 每日时长 / 新项上限 | 15 分钟 / 双拼 4 项·音形 15 字 | 5–60 分钟 | 分布式练习优于集中 |
| 阻断:交错:流 | 60:25:15 → 25:45:30 → 0:40:60 | — | 情境干扰效应 |
| 微块上限 | 10 题 / 降阶 2 次 / 专项 ≤40% 会话 | — | keybr 卡死修复；不练错误 |
| 复习队列上限 | 30 项/天 | 10–100 | 时间预算 |
| 疲劳退出 | acc 峰值−5pp 或 回改率>8% | — | 运动疲劳最早信号 |
| 回归探测 | 2 连错 或 RT>1.5× | — | 防退化最低成本线 |

### 4.6 错误归因（8 类决策树，按序命中即返回）

```
1. skipped / hintLevel≥2 / 无击键且 elapsed>3s → 知识缺失；errPos≤2「拼音不会」≥3「拆字不会」
2. corrected 且自愈<1s → 手误·可自愈（惩罚×0.5，不给连续计数）
3. 邻键(adj 8邻域) 且 iki≤600ms → 运动手误（细分邻键/同指/左右镜像/移行）
4. 音韵对立表命中(z→zh 等) → 音韵混淆 → 动态建 contrast item，不计运动惩罚
5. 近似韵母表命中(in/ing、an/ang…) → 韵母映射混淆
6. iki>1500ms 且非邻键 → 检索犹豫；pos≤2「键位不熟」≥3「拆字/字根检索错误」
7. backspaces≥2 重复删除重启 → 低置信犹豫（即使最终正确记 half-success）
8. 其余 → 兜底：目标键位不熟
```
静态资源：`adj`（物理邻接+同指+镜像）、`contrastMap`、`similarFinal`。一键多韵「韵母选错但键相同」由应用内模拟候选捕获（预期字≠候选字）。

归因画像→处方映射：
| 主导画像 | 结论 | 处方 |
|---|---|---|
| 手误>50%，IKI 低（赶） | 精度问题 | 降速模式（目标 IKI×1.3）+ 邻键干扰组 |
| rtFirst 高、准确 | 知识不牢 | 阻断式重复 + 键位口诀卡（短教后删提示） |
| IKI 高、rtFirst 低、准确 | 肌肉记忆未自动化 | 纯重复阻断练习，提 RT 目标 |
| 混淆对 ≥30% | 系统性混淆 | 最小对立对练习（zì/zhì 对比打） |
| 码长高/回改高/形码段停顿 | 拆字犹豫 | 拆分规则微课 + 字族拆分专练 + 简码教学 |
| contrast ≥3 次 | 方言语音混淆 | contrast item + 对立对处方 |

### 4.7 复习调度（FSRS 简化版，参数固定不训练）

```
R(t) = 0.9 ^ (t / S)      S = 保留率降至 90% 的天数；dueAt = lastReview + S
S0 = 3 天；D0 = 5（难度 1–10）
grade 由打字表现客观产生：pass（对且 RT 达标）| slow（对但慢）| fail（错/提示/放弃）
pass: S' = min(S × (2.2 − 1.2D/10) × (1 + 0.5(1−R_pred)), 365)；D' = max(1, D−0.15)
slow: S' = S × 1.3；D' = min(10, D+0.2)
fail: S' = max(0.5, S×0.4)；D' = min(10, D+0.6)；lapses+1；状态→review/relearn
示例阶梯（D=5）：3 → 6.6 → 14 → 29 → 55 → 90+ 天
```
复习必须以「动手打」完成，不需自评。

### 4.8 专项调度与会话主循环

处方生成：`deficit = 0.45×(1−accLB) + 0.30×clamp01(RT_P50/RT_target−1) + 0.15×混淆率 + 0.10×min(1, lapses_7d/3)`（阶段必修项 +0.1）；W = topK(4)，R = 到期复习 cap30（保留率最低优先）；持久化 prescription 事件供「为什么练这个」解释。

微块（防卡死）：
```
micro_drill(w): level=0(无提示→1键位图→2高亮目标键→3逐键引导); streak=0
  while n<10（硬上限）:
    prompt = sample_words(目标 w, 2~4 字, 干扰=混淆对高频字, 乱序)   // 动态生成防背文本
    if 对且RT达标: streak++ else streak=0
    if streak==3: PASS 出块
    if 连错3: level++（降阶给提示——失败必须改变条件）
    if level>2: break → 放弃本块排回处方，明日再来
  requeue(w, +5min)   // 会话内扩展式重测
```
出题采样：`P(word) ∝ freq^0.5`；30% 名额给混淆对象词 + 到期复习项；本会话不重复。

会话类型 5 种：`diag` / `card`（rtFirst 唯一采集点）/ `drill` / `flow`（三元指标）/ `test`（阶段门）。

主循环：
```
session_start: 首次或距上次诊断≥7天 → diagnostic_probe(90s)
plan = 热身2min(flow 已掌握材料) → 专项微块×k(drill W[:3]) → 交错(W∪R 按2:1乱序)
     → 检验块 60-90s(处方项按20%密度注入) → 文章流收尾(flow)
动态难度：rolling.acc<85% 降难度（不练错误原则）；acc>98% 且 RT≥target×0.9 升难度
同项 3 连错 → 强制降阶 + 10s 微教学卡；块间休息 30s
会话结束三选一取先到：①达标提前结束（处方项全过检验块 且时长≥每日目标60%）
  ②时间到（默认15分钟） ③疲劳退出建议（acc 峰值−5pp 或 回改>8%）
session_end: 物化更新 itemStates → 重算处方 → 阶段门检查 → 庆祝（新掌握n项/掌握环/速度曲线）
  → 防退化：复习永不缺席（已掌握项维持5%采样下限）；断练≥3天→复习权重升至60%+「最小会话5分钟」
```

阶段门（虎码式，带兜底）：
```
stage_gate: 硬条件 = 该阶段全部必修 item state≥learning 且 mastery≥0.7
考试: 90–120s 连续文本（阶段韵母/字按使用频率采样）
通过线: 双拼 acc≥96% ∧ ≥35字/分；音形 4码正确率≥90% ∧ 平均码长≤3
兜底: 失败 3 次 → 定向处方+降阶建议，但自由模式任何时刻可练任何内容（永不锁死）
```

### 4.9 简码掌握语义（按路径记账）

- 判定层接受 codes[] 任一合法路径（判对）；
- 打全码 → `shortcut_used=false`，只累积 char 进度；
- 打简码 → 同时累积 char + jianma 进度；
- 简码教学课强制走简码路径达标；
- attempt 事件带 `code_path` 字段；引擎对「简码依赖症」（shortcut_used 频发且全码零掌握）生成全码补练任务。

---

## 5. 前端架构与交互

### 5.1 技术栈（最终裁定）
| 决策点 | 选择 | 理由 |
|---|---|---|
| 框架 | **Svelte 5（runes）+ TypeScript strict** | 逐键更新细粒度响应式（一次击键只动真正变化的 DOM 节点），运行时 ~10KB，低样板 |
| 构建 | Vite 纯 SPA（非 SvelteKit） | 无 SSR/SEO 需求 |
| 路由 | 自写 ~60 行类型安全 hash router（6 页） | 本地工具，hash 路由 file:// 也能跑 |
| 样式 | Tailwind CSS 4 + CSS 变量主题层 | token 无缝映射 |
| 状态 | Svelte runes（.svelte.ts）+ 引擎独立于框架 | 不引第三方状态库 |
| 存储 | **Dexie 4** | bulkAdd/事务/liveQuery/版本迁移 DSL |
| 状态机 | 手写显式 TS 联合类型（引擎层） | XState 留作升级路径 |
| 图表 | 手写 SVG（sparkline/柱状/热力矩阵） | 避免 100KB+ 图表库 |
| PWA | 不做 | 本地应用天然离线，SW 只带来缓存陈旧 |
| 测试 | Vitest（引擎/判定纯函数）+ Playwright（捕获 E2E） | 判定逻辑必须单测覆盖 |

### 5.2 键盘输入捕获（关键难点）

**事实**：IME 中文态下 `key='Process'/keyCode=229` 不可用，但 **`code`（物理键位）始终有效**；`preventDefault()` 拦不住 fcitx5。

**铁律**：
1. 判定、记录、热力统计**全部基于 `KeyboardEvent.code`**；`key` 仅识别特殊键与调试显示。
2. **绝不与 IME 对抗**：composition 检测 → 条幅引导切英文；提供「继续练习（高级）」降级模式（会话标 `imeSuspect:true`，统计注明可信度降低，不鼓励不默认）。
3. 练习页**不含任何 `<input>/<textarea>`**——window capture 阶段监听；容器 `tabindex="-1"`；`window blur` 自动暂停。

**IME 检测**：`compositionstart` / `keydown.isComposing||keyCode===229||key==='Process'` → 弹条幅；compositionend 后 3s 宽限视为已切走→条幅变绿消失。首次运行自检向导（按 A→S→D→F 看捕获 + 故意切一次 IME 理解条幅），设置页可重跑。

**时序**：优先 `event.timeStamp`（DOMHighResTimeStamp，与 performance.now() 同钟），异常回退 `performance.now()`；相邻 keydown 间隔为负或 >5s → 记 pause 事件，速度统计剔除暂停跨度；`handlerT - e.timeStamp` 作派发延迟自检指标。

**边缘情况**：
| 情况 | 处理 |
|---|---|
| key repeat | `e.repeat` 直接丢弃 |
| Ctrl/Alt/Meta | 不 preventDefault、不计统计（放行系统/IME 快捷键） |
| CapsLock | `getModifierState` 检测 + 条幅提示，判定仍按 code 宽容 |
| Dead/F1-F12/NumLock | 忽略清单 |
| 失焦/Escape | 自动暂停，记 pauseSpan，速度剔除 |
| Tab/Space | 练习中 preventDefault（防跳焦/防滚动） |

**Backspace 双模式**：
| | strict 即错即定 | editable 可回改 |
|---|---|---|
| 语义 | 错即盖章变红强制前进 | 回退可改，原始击键全入日志 |
| 默认用于 | 键位课/字根课/专项/诊断 | 词组/文章跟打（设置可全局改） |
| 指标 | 无回改指标 | 产出回改率；原始错误与修正后正确同时入诊断 |

**指标定义**（`lib/stats/metrics.ts`）：
```
速度 = 上屏字数 / 净时长(剔除暂停) × 60   （字/分钟）
准确率 = 1 − 错误击键 / 总有效击键          （键级诊断用）
码长 = 编码击键(不含退格) / 上屏字数        ← 高 = 拆字犹豫
击键 = 全部击键(含退格空格) / 上屏字数      ← 高 = 肌肉记忆弱
回改率 = Backspace 次数 / 上屏字数 × 100%  ← 高 = 验证习惯问题
```

### 5.3 练习引擎（纯 TS，与 UI 彻底解耦）

```ts
type EngineState =
  | { s: 'ready' }
  | { s: 'prompting'; prompt: Prompt }
  | { s: 'accepting'; buf: SchemeKey[] }
  | { s: 'judged'; verdict: 'ok'|'miss'; reveal?: SchemeKey }
  | { s: 'paused'; at: number }
  | { s: 'sessionEnd'; summary: SessionSummary };

onKey(k) {
  if paused → resume; if not accepting → return;
  log.push(mkEvent(...));                       // ① 记录先行（含错误）
  const v = judge(scheme, expected, k.code);    // ② 纯函数判定（codes[] 多路径匹配）
  v==='ok' ? commitChar() : onMiss(k);          // ③ 更新游标/队列
  queueEmpty ? finishSession() : next;          // ④
  emit();                                       // ⑤ 快照 → Svelte rune → UI
}
```
- `judge` / 出题器 / 采样器全纯函数，Vitest 完整单测；引擎不 import 任何组件。
- **击键路径零 IO、零布局读取**——只做过滤/O(1) 判定/内存 push/快照更新。
- EventBuffer + BatchWriter：缓冲 ≥200 条 或 ≥1s 或会话结束或 pagehide → `db.events.bulkAdd(batch)`；崩溃最多丢最近 1s（写入 ADR）。
- `itemStats` 只在会话结束时聚合更新（写放大 O(会话) 非 O(按键)）。

### 5.4 组件

- **`<TextStream>`**：tokens 状态机（pending/current/correct/wrong/missed）；每字固定 `1.4em` 格宽 cell（CJK 排版关键：节奏来自格子对齐而非字体等宽）；>300 字窗口化渲染当前行±2 行；`scrollIntoView(nearest)`；焦点模式（已打字淡化 30%）。
- **`<CodeBar>`**：双拼期=2 格编码槽+音节回显（**不做候选模拟**——真实双拼选字由词频决定，模拟既不真实又引入无关任务）；音形期=4 格分区（声韵｜形形）+ 迷你候选模拟（仅重码时）+ 首末字根迷你图 + 学习模式字根浮层。状态：idle/partial/commitOk（绿闪 200ms）/commitFail（红 shake，strict 揭示正确键位 800ms）/hint（简码徽章）/paused。
- **`<VirtualKeyboard>`**：键帽三行，特殊声母键帽（主标字母+左上声母+右下韵母）；状态 class：expected（描边脉动）/pressedOk（绿 200ms）/pressedBad（红 shake）/mastered（绿点）/weak（琥珀点）/locked（灰化）。
- **`<RadicalKeyboard>`**（音形期）：25 键字根图，五类笔画分区着色；三种用途：练习浮层 / 诊断热力 overlay / 字根闪卡模式（出「禾」→按键→即时对错）。
- **`<SessionEndOverlay>`**：大数字成绩+对比箭头+「只练错字(n)」「只练慢字(n)」（慢字=延迟>P80）一键重练→直接生成 drill 会话。
- **`<GoalHeader>`**（专项页）：掌握度进度条按本会话实时作答滚动（答对+1 答错清零）+ 连对计数；达标→全屏一次性动效（≤1.5s，reduced-motion 降级静态徽章）+「已加入每日复习队列」；高频奖励会稀释诊断严肃性，动效只在达标瞬间出现一次。
- 补课队列：会话内错过项会话尾部强制重打一遍。

### 5.5 页面架构
```
#/            仪表盘：今日任务卡（到期复习cap30+处方topK4+每日保底文章，显示预计耗时）
              · 薄弱项 Top3（处方入口）· 掌握度键条带（四档色：灰未学/红学习中/琥珀巩固/绿已掌握）
              · sparkline；空态=大按钮「开始 2 分钟键位诊断」（先诊断后出课程）
#/basic       keybr 式解锁关卡列表 → #/basic/:lesson
#/drill/:id   专项（PracticeView + GoalHeader + 补课队列）
#/diagnostic  三段向导：说明 → 运行（每原子项≥3 次+首错加测 2 次探针+总时长 5min 上限）
              → 报告（三元指标卡+热力矩阵+处方清单「生成 3 个专项并加入今日任务」）
#/stats       趋势/热力/三元指标/数据导出导入清空
#/settings    方案/主题/字号/模式默认/全部阈值/SRS 参数/自检向导
```
诊断/考试走同一管线，仅会话类型与判据不同。

### 5.6 主题与可访问性
- Token 层 CSS 变量（`--bg --fg --muted --accent --ok --err --warn --surface`）；三模式浅/深/跟随系统（默认跟随，贴合 Omarchy）。
- 语义色：正确=前景墨色、未打=muted、当前=accent、错误=--err 中性浅底（不用大面积刺眼红块）。
- 字体：不打包 CJK webfont；目标文本 `"Sarasa Mono SC"→"Noto Sans Mono CJK SC"→"Noto Sans CJK SC"`；编码/UI `"JetBrains Mono"→monospace`；字号滑杆 24–64px 默认 36。
- `prefers-reduced-motion` 全动效降级；深色背景 `#12141a` 级非纯黑；连续 25 分钟提示远眺；判定结果 `aria-live="polite"` 播报。

---

## 6. 数据架构（三层铁律）

1. **静态数据**（只读、随版本、永不迁移）→ 打包进 bundle：`dict.chars.json`（codes[] 多路径）、`dict.words.{tier}.json`（tier 分片惰性加载）、`dict.radicals.json`、`dict.jianma.snapshot.json`（v10.x）、`curriculum.json`、`fixtures/`（仅构建期）。
2. **事件数据**（唯一事实源）→ IndexedDB 追加写。
3. **物化数据**（可随时全量重算）→ IndexedDB 缓存表。

### 6.1 IndexedDB store 清单（Dexie v1 一次定稿）

| Store | 主键/索引 | 职责 | 生命周期 |
|---|---|---|---|
| `sessions` | `++id` / `[type+startedAt]` | 会话头：类型、方案、预设、三元汇总 | 永久 |
| `events` | `++id` / `[sessionId+seq]`, `[itemKey]`, `[ts]` | attempt/prescription/review/stage_test 追加事件；**payload schema-on-read 永不升级**；attempt≈350B | 永久；超 200MB 再聚合（二期） |
| `itemStates` | `[scheme+itemType+itemKey]` / `srsDue`, `mastery` | 物化视图（见 §6.2）；含动态 contrast 项 | 可从 events 全量重算 |
| `reviewQueue` | `++id` / `[due]` | 到期复习快照，会话末从 itemStates+now() 重建 | 纯缓存随时丢弃 |
| `meta` | `key` | schema_version、诊断快照、阶段考试记录 | 永久 |

localStorage：设置（全部阈值、练习模式、主题）。

### 6.2 核心事件 schema

```js
// attempt —— 归因与掌握度的事实来源
{ id, ts, sessionId, mode: diag|learn|drill|interleave|stream|review|test,
  promptId,
  target: { text:"双拼", charCount:2,
            perChar: [{ char:"双", codes:["u","l"], itemIds:["init:sh","final:uang","char:双:shuang"] }] },
  typedCodes: ["u","l"], code_path,          // 实际使用的路径（全码/简码）
  perKey: [{ idx, key, dt /*首键=rtFirst*/, ok }],
  errPos, errType,                            // §4.6 归因枚举
  corrected, backspaces, hintLevel, skipped,
  durationMs, codeLen, wpm, acc }

// session / review / prescription / stage_test —— 见算法方案
```

### 6.3 itemStates（物化视图）

```js
{ itemId,                       // "final:uang" | "char:双:shuang" | "contrast:z_zh"
  state: unseen|learning|review|mastered|relearn,
  introducedAt, lastSeen, lastSessionId,
  n, nCorrect, accRoll(窗口20环形), accLB(Wilson90), ewmaAcc(α=0.15),
  rtP50, rtP90, ewmaRt, ikiP50, ikiP90,
  streak, bestStreak,
  S, D, lapses, dueAt, lastReviewTs, lastGrade,
  masteredAt, sessionsSeen(判据要求≥2),
  confusion: { "K": {c, t} },   // ≤8 条，×0.95/天衰减
  errProfile: { slip, contrast, retrieve, knowledge },
  flags, schemaVer }
```

**动态 contrast item 两段式**：静态 bundle 不含；归因树命中时按规则化 ID `contrast:{x}_{y}` 创建写 itemStates；重算器遍历 events 按同一 ID 规则重建，天然幂等。

**简码掌握记账**：判定接受任一合法路径；全码→只记 char；简码→记 char+jianma；attempt 带 code_path。

**导出/导入 JSON**：`{schemaVersion, exportedAt, config, kbVersion, itemStates, confusions, events(可选时间窗), sessions, prescriptions}`；导入按 id 幂等去重、同 id 按 ts 取新；提供「从事件重建状态」按钮（修复/算法升级路径）。

---

## 7. 统一课程大纲

机制 = keybr 式顺序解锁（每课过关才开下一课，阈值下限防卡死）；过关谓词 = 掌握五关课级简化。curriculum.json 由构建期从 item 清单+出题策略生成。

### P1 双拼期（6 课）
| 课 | 内容 | 过关标准 |
|---|---|---|
| P1-0 | 诊断（老用户可跳过） | 产出基线处方 |
| P1-1 | 声母键位（21 键分组，重点 zh/ch/sh→v/i/u） | n≥20 跨≥2 会话、accRoll≥95%、IKI P50≤800ms、近 10 次无同混淆对≥30%、3 连对无提示 |
| P1-2 | 单字母韵母 + 基础音节 | 同上 |
| P1-3 | 双字母韵母（ai an ao ei en er ou） | 同上 |
| P1-4 | 三字母韵母与复用键（ia/ua→x、ing/uai→k…） | 同上 |
| P1-5 | 零声母三规则 + 对比专项（zh/ch/sh、in/ing、an/ang） | 同上 + contrast 项无活动混淆 |
| P1-6 | 二字词（声韵声韵 4 码） | 同上，解锁文章流 |

阶段门 G1：35 字/分 且 96% → 解锁 P2（失败 3 次给处方，永不锁死自由练习）。

### P2 音形期（8 课，毕业线 Tier 1500）
| 课 | 内容 |
|---|---|
| P2-1 | 字根地图：25 键分区 + 6 笔画（闪卡 + rtFirst） |
| P2-2 | 拆字四规则（官方 190 例字为教材；笔画字重复补码/单笔画作字根规则入此课） |
| P2-3 | 高频字全码 Tier500 |
| P2-4 | 特例字（exceptions 展示 + 出简让全） |
| P2-5 | 简码（有简打简，按路径记账语义） |
| P2-6 | 词组四规则 |
| P2-7 | Tier1500 扩展 |
| P2-8 | 文章流整合 |

每课过关 = 完整五关（音形字阈值：acc 90% 起步、rtFirst P50≤1500ms、IKI P50≤2s）。阶段门 G2：acc 90% + 码长≤3。Tier 3500 为可选扩展。

---

## 8. 项目结构

```
src/
  lib/
    scheme/     xiaohe-sp.ts · xiaohe-yx.ts · types.ts     ← 方案数据（纯数据，TS 类型约束）
    capture/    KeyCapture.ts · imeWatch.ts
    engine/     PracticeEngine.ts · judge.ts · prompts.ts · sampler.ts · attribution.ts
    data/       db.ts（Dexie+迁移） · repo/{sessions,items,review}.ts
    stats/      metrics.ts · srs.ts · mastery.ts
    diagnostic/ runner.ts · prescribe.ts
    state/      settings.svelte.ts · engine.svelte.ts · theme.svelte.ts
    router.ts
  components/   TextStream · CodeBar · VirtualKeyboard · RadicalKeyboard · Heatmap
                · Sparkline · GoalHeader · SessionEndOverlay · ImeBanner · PauseOverlay …
  routes/       Dashboard · Basic · Drill · Diagnostic · Stats · Settings
data/
  build/        构建脚本（L1–L7 管线、diff 报告、fixture 校验）
  fixtures/     sp_cases.json(42) · shape_cases.json(190)     ← 进仓库
  refs/         官方参考数据（.gitignore，永不入库）
  src/          dict.chars.json · dict.words.{tier}.json · dict.radicals.json
                · jianma.snapshot.json · curriculum.json · articles/*.json
```

---

## 9. 里程碑

| 里程碑 | 内容 | 验收 |
|---|---|---|
| **M1**（1~2 周） | 脚手架 + KeyCapture + IME 检测 + 判定纯函数 + 引擎状态机 + strict PracticeView（无候选栏）+ Dexie v1 + Vitest/Playwright 骨架 | 全项目风险最集中处（键盘捕获）可测 |
| **M2** | 双拼方案数据 + 42 fixture 门禁 + 简化 CodeBar + VirtualKeyboard + P1 六课 + 解锁机制 + SessionEnd | 可自用练双拼 |
| **M3** | 诊断向导 + 归因树（双拼 6 类）+ 处方 + drill 微块 + 掌握五关 + FSRS 复习 + 仪表盘任务卡 | **闭环跑通 = v1 验收线** |
| **M3.5** | 二字词 + 文章流（内置三层语料 + corpus 管线）+ 用户导入 + 一键重练错/慢字 | 日常练习完整 |
| **M4** | 音形：IDS 构建管线 + 190 fixture 门禁 + RadicalKeyboard + 字根闪卡 + 4 码候选模拟 + 简码课 + 拆分规则课 | P2 全部课程 |
| **M5** | 阶段门考试 + 统计图表 + 导出导入 + 许可标注核查 + 打磨 | v1 发布 |

**MVP（v1 双拼期）必须进**：code 捕获+IME 检测+判定引擎、P1 六课+解锁、card/drill/flow 三会话、归因树双拼子集、诊断向导、处方+五关+SRS、仪表盘、一键重练、简化 CodeBar、导出导入、阈值全可配置。
**明确推迟**：候选栏模拟、字根闪卡、简码/音形/辅助码（M4/二期）、daily 聚合（容量触发）、丰富图表、多套主题、PWA（永久不做）。

---

## 10. 风险 Top5

| 风险 | 缓解 |
|---|---|
| ① 形码引擎与官方查形 diff <99.5%（几何判定与例外长尾） | exceptions.yaml 快速通道；音码 100% 先行独立验收；190 例 fixture 每次构建必跑；diff 报告归档追踪收敛趋势 |
| ② 数据许可链（hanziDB.csv MIT 未验证、底料切换牵连） | CI 许可门禁脚本先行于功能开发；LICENSES.md 自动生成；底料可切换设计（yi-bai/ids 主 → makemeahanzi 备） |
| ③ 浏览器捕获边缘（Chrome 中文态、CapsLock、失焦） | composition 条幅+降级模式标记 imeSuspect；Playwright 捕获回归集；Omarchy+Chrome 真机清单每次发版手测 |
| ④ 掌握判据过严致卡死/流失 | 阈值下限；降阶两级后放弃排回；失败 3 次给处方但永不锁死自由练习；15 项阈值全部可配置 |
| ⑤ 官方数据不可分发+版本漂移 | 简码钉死 v10.x 快照+schema_version；官方资源只链接不复制；构建期 diff 报告随版本归档 |

---

## 11. 红线（版权与合规）

1. 官方码表、教程文本、字根图**只链接不复制**；字根讲解自写表述（可陈述规则内容+注明出处 flypy.cc/help）+ 自绘 SVG 示意。
2. 官方参考数据（查形抓取、zerovip、rime schema）仅开发期使用，存 `refs/`（.gitignore），CI 扫描发布目录无其内容指纹。
3. 内置文章语料只用公有领域**原始文本**（作者逝世超 50 年）与自写短文；整理版/注释版/翻译版不收；附出处清单。
4. 用户导入内容全程本地处理、不联网，内容责任用户自负（设置页/导入页注明）。
5. 应用名 Type-Learn，不用「鹤」字品牌词；方案页注明「适用于小鹤双拼/小鹤音形（flypy.cc），小鹤方案版权归作者所有，本项目为非官方练习工具」。
6. 发布数据按底料许可标注（yi-bai/ids→MIT 链全绿；若切 makemeahanzi→数据文件标 LGPL-3.0+）；代码 MIT。

---

## 附：实施提示

- M1 第一个 PR：脚手架 + `KeyCapture` + IME 检测 + 判定纯函数 + Vitest 测试——不依赖任何码表数据，最快验证键盘捕获这个最高风险环节。
- 数据先行顺序：双拼方案数据（纯规则，风险低）可在 M2 前完成；音形 IDS 管线（风险高）应在 M3 闭环稳定后、M4 之前启动，留足 diff 收敛时间。
- 所有算法阈值集中在一张可配置表（§4.5），UI 设置页直接照此生成。
