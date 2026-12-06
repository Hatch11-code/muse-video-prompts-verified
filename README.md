# muse-video-prompts 検証済みカタログ（日本語）

AI動画生成プロンプト集 [apimodels/muse-video-prompts](https://github.com/apimodels/muse-video-prompts) の中から、**実際に生成して結果を検証したものだけ**を集めた日本語カタログです。成功例だけでなく、生成できなかった失敗例もそのまま載せています。

- 検証環境：Muse 内蔵の動画生成（単条10秒まで）
- 検証方法：生成 → フレーム抽出で出来栄えを確認 → 採用可否を記録
- 動画本体は TikTok [@mugi_ai_lab](https://www.tiktok.com/@mugi_ai_lab) / Instagram [@mugi.muse_lab](https://www.instagram.com/mugi.muse_lab) に投稿しています

## 収録プロンプト

| ID | タイトル | 作者 | 検証結果 |
|---|---|---|---|
| MV179 | 大阪風の商店街・黄昏の追跡ショット | @Super_Nius | 生成成功 |
| MV174 | 江南の銀杏並木・晩秋 | @RockTheWind | 生成成功 |
| MV169 | チベットの古い町と黒いヤク | @leaf_sanren | 生成成功 |
| MV153 | 海辺の坂道を自転車で下る日常系アニメ | @Polaksky | 生成成功（アニメ版・実写版の2種類） |
| MV157 | 翡翠の洞窟と光る錦鯉の泉 | @hanagekkou | 生成成功 |
| MV152 | ゴッホ《星月夜》のアニメーション | @voidJan | 生成失敗（重要な失敗例） |

---

## MV179：大阪風の商店街・黄昏の追跡ショット

![MV179 生成結果](images/MV179.jpg)

- 原作者：@Super_Nius（https://x.com/Super_Nius）
- 元の投稿：https://x.com/Super_Nius/status/2112961487107149929
- カタログ：https://apimodels.app/muse-video-prompts/cinematic-story#prompt-cmw1k9xij005b7qxcc5eg7f4h
- カテゴリ：Cinematic and story
- 検証日：2026-12-05 ／ 結果：**生成成功**
- メモ：縦型（720×1280）・10秒で生成。振り向いて笑う動きまで自然。商店街の看板類の再現度が高い。

プロンプト全文：

```text
黄昏时分的日本大阪风商业街，一位二十多岁的东亚女生走在人流中：深棕色长发扎成低马尾，穿米色风衣（腰间系带、后背有挡风片），脖子上围着米黑格纹拼棕色印花的围巾。镜头从她身后中景平稳跟拍，她匀速向前走，长发和风衣下摆随步伐轻轻摆动；街道左侧是电车轨道，一辆红白相间的电车缓缓驶过，右侧是鳞次栉比的小店：章鱼烧店、居酒屋挂着红色灯笼，红白配色的醒目招牌、SALE立牌、自动售货机、电线杆和纵横交错的电线，行人擦肩而过、各自忙碌不看镜头。走到一半，她缓缓回头看向镜头（先动肩膀再转头，马尾轻轻甩起），露出浅浅的微笑；镜头顺势缓缓推近成面部特写，她的笑容逐渐放大，最后开怀大笑，眼睛弯成月牙，几缕发丝被微风吹过脸颊。光线是黄昏暖金色，柔和侧逆光，轻微胶片颗粒，暖调干净通透，皮肤保留自然质感，背景人流虚化。一镜到底的云台稳定跟拍，只做一个连续运镜：跟拍+缓推。表情渐变自然：平静→浅笑→开怀大笑，动作链单一连贯。
负面要求：不要水印和文字叠加，不要突然转身或跳切，不要夸张美颜滤镜，背景行人不要盯镜头，主角不要换脸换装。
```

---

## MV174：江南の銀杏並木・晩秋

![MV174 生成結果](images/MV174.jpg)

- 原作者：@RockTheWind（https://x.com/RockTheWind）
- 元の投稿：https://x.com/RockTheWind/status/2116498141826662402
- カタログ：https://apimodels.app/muse-video-prompts/documentary-landscape#prompt-cmw1k9wyn00567qxc38ti9r7o
- カテゴリ：Documentary and landscape
- 検証日：2026-12-05 ／ 結果：**生成成功**
- メモ：カタログ指定は4:3だが、縦型（720×1280）・10秒でも生成できた。銀杏並木の光と生活感のある街並みが再現された。

プロンプト全文：

```text
生成一段10秒的写实电影感视频，4:3画幅，正常速度，自然连贯的长镜头。
场景是中国江南一座安静小城的老城区银杏大道，时间为深秋下午接近傍晚。低角度的金色阳光穿过道路两侧高大茂密的银杏树，照亮略显陈旧的灰色柏油路。整条街道被金黄色银杏叶包围，地面散落着厚薄不均的落叶，部分叶片堆积在路边和排水沟旁。道路两侧是低矮的老居民楼、褪色的米黄色墙面、旧式铁门、小杂货店和街边咖啡馆。店门口摆着木椅、绿植、塑料筐和几辆停靠的自行车。远处有慢慢散步的居民和一位推车经过的老人。环境真实、略显杂乱，充满秋日小城的生活气息，而不是刻意布置的空旷摄影场景。
一位二十多岁的东亚女性，黑色自然长发，穿宽松的奶油白色针织毛衣，搭配浅棕色长裤、白色平底帆布鞋，背着一个小巧的棕色帆布斜挎包。她骑着一辆复古奶油白色城市自行车，自行车有细长金属车架、棕色皮质车座和前方小藤篮，藤篮中放着一束简单的淡紫色小雏菊。
她从画面右侧靠近街边的位置自然骑入银杏大道，双手轻扶车把，保持真实而平稳的骑行速度。她的双腿自然交替踩踏脚踏板，车轮正常转动，身体随骑行动作保持轻微的平衡变化。秋风不规则地吹动她的长发、针织衫衣角和斜挎包带。经过一段铺满落叶的道路时，前轮轻轻带起几片金黄色银杏叶，叶片在空气中短暂翻动后自然落回地面。她轻轻偏头望向道路左侧被夕阳照亮的银杏树，神情平静放松，随后继续目视前方骑行。
镜头从道路右侧的中景开始，以接近人眼的高度平稳跟随她骑行。镜头与自行车保持自然的移动速度，先从侧前方拍摄她的面部、双手和车篮，随后缓缓移动到侧面，再自然过渡到侧后方，最终跟随她骑向银杏大道深处。随着镜头移动，道路两侧金黄色树冠逐渐展开，远处的居民楼、街边店铺和斑驳阳光自然进入画面。整个镜头保持轻微而克制的手持起伏，像摄影师正骑着另一辆自行车在旁边平稳跟拍。全程一个连续镜头，不切换机位，不突然改变拍摄方向。
整体呈现温暖、明亮、治愈、略带怀旧的深秋氛围。金黄色银杏树叶、奶油白色针织衫、暖棕色街道细节、柔和自然高光与真实阴影。适度胶片颗粒，真实皮肤、衣物、金属车架和落叶纹理。背景保留清晰可辨认的居民生活细节。树叶随风轻微摆动，落叶运动符合真实重力和风向，自行车车轮、脚踏板、车链和人物腿部运动符合真实物理规律。
环境声音为轻柔秋风、真实自行车轮胎碾过柏油路和落叶的声音、细微车链转动声，以及远处模糊的街道生活声。不需要人物对白，不添加背景音乐。
避免过度磨皮、夸张虚化、过度饱和、僵硬摆拍、慢动作、突然切镜、人物变脸、肢体畸形、自行车车轮变形、脚踏板与腿部运动不一致、车把位置变化、背景扭曲、落叶大量漂浮、人物与自行车穿过物体。画面不添加字幕、水印或界面元素。
```

---

## MV169：チベットの古い町と黒いヤク

![MV169 生成結果](images/MV169.jpg)

- 原作者：@leaf_sanren（https://x.com/leaf_sanren）
- 元の投稿：https://x.com/leaf_sanren/status/2115780679669858611
- カタログ：https://apimodels.app/muse-video-prompts/documentary-landscape#prompt-cmw1k9wep00517qxco4vsdbmh
- カテゴリ：Documentary and landscape
- 検証日：2026-12-05 ／ 結果：**生成成功**
- メモ：縦型（720×1280）・10秒で生成。雪山と古鎮、黒いヤクの質感がドキュメンタリー調に仕上がった。

プロンプト全文：

```text
藏区小镇古道与黑牦牛：藏区高原古镇依山而建的石板坡道，两侧是斑驳沧桑的藏式白墙平房与深色木质彩绘门窗，屋顶悬挂的彩色风马旗在微风中轻微飘动。远景是阴云笼罩下的险峻高耸雪山山峰。中景一名身穿传统深褐色藏袍的藏民缓步向石板路深处走去，背对镜头；近景右侧一头体型壮硕、毛色浓密的黑牦牛甩着尾巴慢步漫游。慢速手持摄影机缓步前移跟拍，带有自然呼吸感微颤。真实高原阴天漫射光，冷灰调色，空气中充满真实微尘与古道石板漫反射。16:9横屏，10秒，一镜到底，严禁艳俗高光与AI塑料平滑感，超写实纪录片质感。
```

---

## MV153：海辺の坂道を自転車で下る日常系アニメ

![MV153 生成結果](images/MV153.jpg)

![MV153 実写版](images/MV153-live.jpg)

- 原作者：@Polaksky（https://x.com/Polaksky）
- 元の投稿：https://x.com/Polaksky/status/2112540091663155515
- カタログ：https://apimodels.app/muse-video-prompts/fantasy-animation#prompt-cmw1k9uil004l7qxciw9gip6i
- カテゴリ：Fantasy, animation and CG
- 検証日：2026-11-28 ／ 結果：**生成成功（アニメ版・実写版の2種類）**
- メモ：アニメ版は日常系の質感がよく出た。同じプロンプトで実写版も生成でき、後ろ姿・引きの画作りで顔の崩れを回避できた。

プロンプト全文：

```text
请制作一段唯美的日常系动漫短片：一位女学生在日落时骑着自行车从海边陡坡下行，特写她的微笑；随后她在铁路道口等候，一列小火车从闪着光的夏日云层下驶过。配上蝉鸣、车铃声与柔和的钢琴旋律。
```

---

## MV157：翡翠の洞窟と光る錦鯉の泉

![MV157 生成結果](images/MV157.jpg)

- 原作者：@hanagekkou（https://x.com/hanagekkou）
- 元の投稿：https://x.com/hanagekkou/status/2115708607497138599
- カタログ：https://apimodels.app/muse-video-prompts/fantasy-animation#prompt-cmw1k9uyu004p7qxcs05cj74z
- カテゴリ：Fantasy, animation and CG
- 検証日：2026-11-28 ／ 結果：**生成成功**
- メモ：光る錦鯉と洞窟の質感が安定して出た。長文の英語プロンプトでも破綻しにくい例。

プロンプト全文：

```text
「In a single wide-angle shot, the camera moves slowly and smoothly through an emerald-hued cavern filled with floating, luminous particles, approaching the surface of a pristine spring. Beneath the water, pink, light blue, and pale purple koi swim gracefully, their scales shimmering with dancing reflections. The camera glides just above the water’s surface—shifting focus between droplets in the foreground and the rugged rock faces—revealing the depth of the cavern. A blend of blue-green light and soft purple shadows creates an atmosphere of ethereal tranquility, bathed in a dreamlike, cinematic color palette. Aspect ratio: 16:9. Please create a 10-second video.」
```

---

## MV152：ゴッホ《星月夜》のアニメーション

- 原作者：@voidJan（https://x.com/voidJan）
- 元の投稿：https://x.com/voidJan/status/2108198418728595864
- カタログ：https://apimodels.app/muse-video-prompts/fantasy-animation#prompt-cmw1k9uel004k7qxcghcflgst
- カテゴリ：Fantasy, animation and CG
- 検証日：2026-11-28 ／ 結果：**生成失敗（重要な失敗例）**
- メモ：同じ条件で生成できなかった。油画の厚塗り質感を動画化する指定が難しい例として記録する。

プロンプト全文：

```text
梵高《星月夜》油画风格，厚涂笔触清晰可见，笔触随画面流动，钴蓝与群青为主色调，铬黄星光与暖黄窗灯点缀，漩涡状夜空，后印象派，画布质感，电影级光影
```

---

## ライセンスと出典

各プロンプトの著作権は原作者に帰属し、出典カタログ（apimodels/muse-video-prompts）のライセンス **CC BY 4.0** に従って、作者名・出典を明記して収録しています。このリポジトリの検証メモ・構成も CC BY 4.0 で公開します。利用する場合は原作者へのクレジットを入れてください。

検証と編集：symptom（[@Hatch11-code](https://github.com/Hatch11-code)）
