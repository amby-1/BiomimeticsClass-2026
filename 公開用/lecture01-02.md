# 第1・2回　身体性知能とは何か：ガイダンス，身体性入門，力学系の基礎

---

# 1. ガイダンス

バイオミメティクス特論（Advanced Topics in Biomimetics），2026年度．担当：安部 祐一（メカトロニクス研究室）．

## この講義の狙い

生物の形をまねる（バイオミメティクス）だけでなく，**身体性**の観点から知能を考え直す．

- **身体性**（Embodiment）：生物の知的な振る舞いは，脳内での計算処理のみによって生じるのではなく，身体の物理構造と環境との相互作用を通じて創発する，という立場．
- **身体性知能**：脳の中の計算だけでなく，身体と環境の相互作用から生まれる知的な振る舞い．

これを，力学系（微分方程式で書かれたシステム）の言葉で，講義とシミュレーション演習を通して学ぶ．

## 授業計画

毎回，前半が講義，後半が演習．演習は，終わり次第退室してよい．

| 回 | 日付 | 内容 | 演習 |
|---|---|---|---|
| 1・2 | 12月7日（月） | イントロダクション：身体性知能とは何か | 減衰バネ振動系のシミュレーション |
| 3・4 | 12月14日（月） | 身体構造による運動の受動安定化（SLIP モデル導入） | 走行のシミュレーション |
| 5・6 | 12月21日（月） | 身体構造による運動の受動安定化（SLIP モデル解析） | 平衡点の導出と安定解析 |
| 7・8 | 1月14日（木） | 身体構造による運動の受動安定化（受動歩行モデル導入） | 歩行のシミュレーション |
| 9・10 | 1月18日（月） | 身体構造による運動の受動安定化（受動歩行モデル解析） | 周期倍分岐とカオス |
| 11・12 | 1月25日（月） | 神経系と身体の協調による運動知能（神経振動子） | 振動子と結合振動子のシミュレーション |
| 13・14 | 2月1日（月） | 神経系と身体の協調による運動知能（CPG による歩容生成） | 歩行モデルのシミュレーション |
| 15 | 2月8日（月） | 最終レポートに向けた自習（進捗次第） | — |

第3–6回で走行運動，第7–10回で歩行運動，第11–14回で自律分散的協調運動を扱う．

## レポートと評価

レポート3つの合計100点で評価する．

| レポート | 範囲 | 締切 |
|---|---|---|
| ① | 走行運動（第3–6回） | 1月13日（水）23:59 |
| ② | 歩行運動（第7–10回） | 1月24日（日）23:59 |
| ③ | 自律分散的協調運動（第11–14回） | 2月8日（月）23:59 |

- 課題：演習問題の解答と考察．
- 提出：Moodle（予定）．PDF で，ファイル名は「学籍番号_名前.pdf」．
- 隣の席の人と議論してよい．演習の時間内に済ませてしまうのがよい．
- AI はツールとして使ってよい．ただし，結果の解釈は自分で考えること．

日程と締切は現時点での予定で，進行状況によって変更することがある．

## 毎回の準備

演習は Google Colab を使い，実際にプログラムを動かしながら進める．

- 必携 PC と，計算用の筆記具を毎回持参する．
- 講義室でネットワーク（HU-CUP または eduroam）に接続できるようにしておく．[接続方法（情報メディア教育研究センター）](https://www.media.hiroshima-u.ac.jp/services/hinet/wifi/)
- Google アカウント（大学または個人）にログインできるようにしておく．[大学の Google アカウントへのサインイン方法](https://www.media.hiroshima-u.ac.jp/services/googleworkspace/signin/)

## 教科書と資料

- 指定教科書：大脇 大・福原 洸・増田 容一『身体性知能とシステム・制御』コロナ社，2025年．今回の内容は1章と付録 A.1，A.2 に対応する．
- 講義資料：このページ（GitHub）．毎回，同じ場所に追加する．

---

# 2. 身体性入門

## 2.1 生物の運動知能はすごい

<table>
<tr>
<td width="25%"><a href="https://www.youtube.com/watch?v=RG9TMn1FJzc"><img src="https://img.youtube.com/vi/RG9TMn1FJzc/mqdefault.jpg" width="200" alt="ダムの壁を登るアイベックス"></a></td>
<td width="25%"><a href="https://www.youtube.com/watch?v=1ro6PNqkHEM"><img src="https://img.youtube.com/vi/1ro6PNqkHEM/mqdefault.jpg" width="200" alt="隙間をくぐるゴキブリ"></a></td>
<td width="25%"><a href="https://www.youtube.com/watch?v=YWb8noMoM68"><img src="https://img.youtube.com/vi/YWb8noMoM68/mqdefault.jpg" width="200" alt="滝を跳び越えるサケ"></a></td>
<td width="25%"><a href="https://www.youtube.com/watch?v=2CFckjfP-1E"><img src="https://img.youtube.com/vi/2CFckjfP-1E/mqdefault.jpg" width="200" alt="隙間を抜けるオオタカ"></a></td>
</tr>
<tr>
<td><b>ヤギ</b>（アイベックス）<br>ダムの急な壁面を，わずかな足場で登る</td>
<td><b>昆虫</b>（ゴキブリ）<br>体高の約1/4の隙間をくぐり，押しつぶされても走り続ける</td>
<td><b>魚</b>（サケ）<br>激しい流れの中で，滝を跳び越える</td>
<td><b>鳥</b>（オオタカ）<br>翼をたたみ，体の幅ほどの隙間を高速で抜ける</td>
</tr>
</table>

**共通点**

- 環境は不確かで，事前に細かく計画できない．
- 運動は速く，神経の伝達や筋の応答の遅れに比べて余裕がない．
- それでも失敗しない．

> **問い**　どうやってこんな動きができているのか．頭で一生懸命考えているのか．

---

## 2.2 脳がなくても動く

動物実験の映像を含む．

### 例①　死んだマスが流れをさかのぼる

<table>
<tr>
<td width="30%"><a href="https://www.youtube.com/watch?v=30__n_86ysI"><img src="https://img.youtube.com/vi/30__n_86ysI/mqdefault.jpg" width="200" alt="James Liao TEDxUF"></a></td>
<td>
<b>事実</b>　円柱の後ろにできる規則的な渦の列（カルマン渦列）の中に死んだマスを置くと，身体が渦に合わせてしなり，上流に向かって進む（Beal et al. 2006）．<br><br>
<b>言えること</b>　神経系の関与がゼロでも，柔らかい身体と流れの相互作用だけで推進が生まれる．<br><br>
動画：共著者 James Liao の講演．冒頭に実験映像がある．解説は <a href="https://www.youtube.com/watch?v=mgYqgU9VoY0">Russ Tedrake の説明</a> も分かりやすい．
</td>
</tr>
</table>

### 例②　除脳ネコの歩行

<table>
<tr>
<td width="30%"><a href="https://www.youtube.com/watch?v=wPiLLplofYw"><img src="https://img.youtube.com/vi/wPiLLplofYw/mqdefault.jpg" width="200" alt="除脳ネコのトレッドミル歩行"></a></td>
<td>
<b>事実</b>　大脳を切り離したネコの中脳の一部を電気刺激すると，トレッドミルの上で歩く．刺激を強くすると，歩行，速歩，ギャロップへと歩容が変わる（Shik et al. 1966）．<br><br>
<b>言えること</b>　刺激は一定の強さの入力で，リズムを持たない．脚を動かすリズムと歩容は，脊髄の神経回路，身体，感覚フィードバックが作っている．
</td>
</tr>
</table>

### 例③　神経索を切断したムカデ

<table>
<tr>
<td width="30%"><a href="https://www.youtube.com/watch?v=gLMrh_6r760"><img src="https://img.youtube.com/vi/gLMrh_6r760/mqdefault.jpg" width="200" alt="ムカデの歩行と遊泳"></a></td>
<td>
<b>事実</b>　ムカデは陸では歩き，水中では脚をたたんで胴体をくねらせて泳ぐ．腹部の神経索を途中で切断すると，切断部より後ろの体節は，陸では協調して歩くが，水中に入っても泳がない（Yasui et al. 2019）．<br><br>
<b>言えること</b>　歩行は，各体節の局所的な神経回路と脚の接地の感覚で作られる．泳ぎへの切り替えには脳からの指令が要る．<br><br>
切断実験の映像：<a href="https://www.nature.com/articles/s41598-019-53258-3">論文</a>の Supplementary Movie S5（陸上），S6（水中）．
</td>
</tr>
</table>

### まとめ：運動機能は身体に外注されている

- 脳の機能を除いても，運動は続く．
- 脳は「いつ，どの運動をするか」を決める．運動そのものの生成と調整は，身体の側に**外注**されている．
- 外注先は2段ある．

| 外注先 | 例 | この講義では |
|---|---|---|
| 身体そのもの（形，柔らかさ，弾性） | ① 死んだマス | 第3–10回：SLIP，受動歩行 |
| 局所の神経回路と身体の組 | ② 除脳ネコ，③ ムカデ | 第11–14回：CPG |

---

## 2.3 ひと昔前のロボット

人工物ではどうか．

<table>
<tr>
<td width="25%"><a href="https://www.youtube.com/watch?v=Bmglbk_Op64"><img src="https://img.youtube.com/vi/Bmglbk_Op64/mqdefault.jpg" width="200" alt="ASIMO"></a></td>
<td width="25%"><a href="https://www.youtube.com/watch?v=21hTsTvx_iI"><img src="https://img.youtube.com/vi/21hTsTvx_iI/mqdefault.jpg" width="200" alt="産業用ロボットによるスポット溶接"></a></td>
<td width="25%"><a href="https://www.youtube.com/watch?v=GmU7SimFkpU"><img src="https://img.youtube.com/vi/GmU7SimFkpU/mqdefault.jpg" width="200" alt="Shakey"></a></td>
<td width="25%"><a href="https://www.youtube.com/watch?v=g0TaYhjpOfo"><img src="https://img.youtube.com/vi/g0TaYhjpOfo/mqdefault.jpg" width="200" alt="DARPA Robotics Challenge の転倒場面"></a></td>
</tr>
<tr>
<td><b>ASIMO</b>（Honda，2000年–）<br>全関節を高ゲインで位置制御し，センサ情報を基に目標の運動を追従する</td>
<td><b>産業用ロボット</b><br>硬いリンク，高い減速比，高ゲインの位置制御．環境の側を整えて成立する</td>
<td><b>Shakey</b>（SRI，1966–72年）<br>観測し，モデルを作り，計画し，実行する．1つの動作に長い時間がかかる</td>
<td><b>DARPA Robotics Challenge</b>（2015年）<br>当時の最先端のロボットが，ドアや段差で倒れる</td>
</tr>
</table>

**共通点**

- 身体は「制御される対象」．身体のダイナミクスは，制御で打ち消すべきものとして扱う．
- 賢さはすべて計算機の側にある．
- その結果，エネルギー効率が悪く，想定外の環境に弱い．

**エネルギー効率の比較**　移動の比コスト（Cost of Transport）は，質量 $m$ の身体が距離 $d$ を移動するのに使ったエネルギー $E$ を，重さと距離で割った無次元量である．

$$
c_t = \frac{E}{m g d}
$$

| | $c_t$ |
|---|---|
| ヒトの歩行 | 0.2 |
| ASIMO（推定） | 3.2 |
| 受動歩行を基にした二脚ロボット（Cornell） | 0.2 |

（Collins et al. 2005）

---

## 2.4 最近のロボット

### ① 柔らかいロボット

<table>
<tr>
<td width="30%"><a href="https://www.youtube.com/watch?v=ZKOI_lVDPpw"><img src="https://img.youtube.com/vi/ZKOI_lVDPpw/mqdefault.jpg" width="200" alt="ジャミンググリッパ"></a></td>
<td><b>ジャミンググリッパ</b>（Brown et al. 2010）<br>粉体を詰めた袋を物体に押し当て，中の空気を抜いて固める．物体の形の計測も，指の軌道の計画もしない．</td>
</tr>
<tr>
<td><a href="https://www.youtube.com/watch?v=1vkQ3SBwuU4"><img src="https://img.youtube.com/vi/1vkQ3SBwuU4/mqdefault.jpg" width="200" alt="Octobot"></a></td>
<td><b>Octobot</b>（Wehner et al. 2016）<br>硬い部品を持たない自律ロボット．燃料の化学反応で生じる気体と，流路でできた論理回路で，腕を交互に動かす．</td>
</tr>
</table>

### ② 弾性と受動的な運動を使う歩行ロボット

<table>
<tr>
<td width="25%"><a href="https://www.youtube.com/watch?v=dl7KUUVHC-M"><img src="https://img.youtube.com/vi/dl7KUUVHC-M/mqdefault.jpg" width="200" alt="ATRIAS"></a></td>
<td width="25%"><a href="https://www.youtube.com/watch?v=DdojWYOK0Nc"><img src="https://img.youtube.com/vi/DdojWYOK0Nc/mqdefault.jpg" width="200" alt="Cassie"></a></td>
<td width="25%"><a href="https://www.youtube.com/watch?v=rJ56d1UTlKQ"><img src="https://img.youtube.com/vi/rJ56d1UTlKQ/mqdefault.jpg" width="200" alt="Cornell Ranger"></a></td>
<td width="25%"><a href="https://www.youtube.com/watch?v=wwH40rYJt9g"><img src="https://img.youtube.com/vi/wwH40rYJt9g/mqdefault.jpg" width="200" alt="BirdBot"></a></td>
</tr>
<tr>
<td><b>ATRIAS</b>（Hubicki et al. 2016）<br>バネと質点のモデル（SLIP）と同じ運動をするように，身体を設計した二脚</td>
<td><b>Cassie</b><br>ATRIAS の後継．脚に板バネを持つ．2022年に100 m を24.73秒で走った</td>
<td><b>Cornell Ranger</b><br>受動歩行の考え方に基づく．2011年，1回の充電で約65 km を歩いた</td>
<td><b>BirdBot</b>（Badri-Spröwitz et al. 2022）<br>鳥の脚の腱の仕組みをバネとワイヤで再現し，少ない制御で歩く</td>
</tr>
</table>

原点となった受動歩行機：モータも制御もなく，坂を下るだけで歩く．

<table>
<tr>
<td width="30%"><a href="https://www.youtube.com/watch?v=WOPED7I5Lac"><img src="https://img.youtube.com/vi/WOPED7I5Lac/mqdefault.jpg" width="200" alt="McGeer の受動歩行機"></a></td>
<td width="30%"><a href="https://www.youtube.com/watch?v=e2Q2Lx8O6Cg"><img src="https://img.youtube.com/vi/e2Q2Lx8O6Cg/mqdefault.jpg" width="200" alt="Collins の受動歩行機"></a></td>
</tr>
<tr>
<td>McGeer の受動歩行機（McGeer 1990）</td>
<td>Collins の3次元受動歩行機</td>
</tr>
</table>

**共通点**

- 柔らかさ，弾性，形を，打ち消すのではなく**使う**．
- 制御がすることは減る．ATRIAS は第3–6回（SLIP），Ranger と受動歩行機は第7–10回（受動歩行）で扱う内容の実例である．

---

## 2.5 身体性と Morphological Computation

### この講義での身体性

> **身体性（Embodiment）**
> 生物の知的な振る舞いは，脳内での計算処理のみによって生じるのではなく，身体の物理構造と環境との相互作用を通じて創発する，という立場．

2.2（脳がなくても動く）と 2.4（最近のロボット）の例は，この立場を裏づけている．

### Morphological Computation

> **Morphological Computation**
> システムの物理的形態自体が，情報処理や制御タスクに貢献すること．

指定教科書の定義に倣う．

- この概念は，身体の形状，構造，材料特性が，計算や制御の一部を担うという考えに基づく．
- つまり，システムの動作や機能は，その形態学によって部分的に決定され，外部の制御システムに頼るだけではない．

Pfeifer ら（2006）は，計算や制御の一部を担うものを，次の3つに大別している．

| 担い手 | 例 |
|---|---|
| センサの形態（どこに，どう配置するか） | 昆虫の複眼：個眼の間隔が場所によって違い，前進するときの景色の見かけの動きの差を，配置が補正する |
| 形と材料 | 脚のバネ，柔らかい指，魚のしなやかな胴体 |
| 環境との相互作用 | 重力と坂を使う受動歩行，渦を使うマス |

### 今日見た例を言い直す

| 例 | 身体が肩代わりしている処理 |
|---|---|
| 死んだマス，受動歩行機 | 運動パターンの生成と安定化 |
| 脚のバネ（ATRIAS，Cassie，動物の腱） | 着地の衝撃の吸収，エネルギーの回収，外乱への遅れのない応答 |
| ジャミンググリッパ | 物体の形に合わせた把持形状の決定 |

### 利点と代償

| 利点 | 代償 |
|---|---|
| センサ，計算，エネルギーが要らない（計算コスト低く，エネルギー効率高い） | 身体に作り込んだ機能は，後から書き換えにくい |
| 応答に遅れがない | 1つの身体でできる運動の種類が限られる |

### 未解決な点

身体性の研究はまだ発展途上であり，例えば以下の点はまだ未解決である．

- 身体のどのような要素がどれだけの制御・情報処理を担っているかの定量的な評価手段がない
- 目的の機能を持つ身体をどのように設計するか

### AI時代の身体性の意義

- 学習で得た制御則（方策）も，身体のダイナミクスの上で働く
- 身体がうまく設計できていれば学習すべきことは減る．そうでなければ増える．
- 身体性をうまく使うことでエネルギー効率，計算コスト削減などのメリットを活かせる

AIと身体デザインをうまく組み合わせて補完することが大事なのではないか．

### この講義で扱うこと

身体性を，数理を使って古典的な例から学ぶ．

| 回 | 題材 | 身体と制御の関係 |
|---|---|---|
| 3–6 | SLIP モデル | バネ1本と質点で走行を表す．制御なしで運動が安定になる条件を調べる |
| 7–10 | 受動歩行 | 重力だけで歩く．安定性，分岐，カオス |
| 11–14 | CPG | 神経回路の振動子と身体を結合する．環境に応じて運動が変わる |

---

# 3. 力学系の基礎

## 導入：なぜ力学系か

- 身体と環境の運動は，ニュートンの運動方程式，すなわち微分方程式に従う．
- 微分方程式で書かれたシステムを**力学系**と呼ぶ．身体性を数理で扱うことは，力学系を扱うことである．
- 今日は，次回以降で毎回使う道具をそろえる：状態方程式，平衡点，線形化，固有値による安定判別，数値解法．

全体を通して，次の**減衰バネ振動系**を例にする．質量 $m$ の質点が，バネ（定数 $k$）とダンパ（粘性係数 $c$）で壁につながれている．変位を $q$ とする．

$$
m\ddot q + c\dot q + kq = 0 \qquad (m > 0,\ k > 0)
$$

---

## ① 状態方程式と状態量

### 状態量

**状態量**（状態変数）：ある時刻の値が決まれば，それ以降の運動がただ1つに決まる変数の組．

- バネの系では，位置 $q$ だけでは足りない．同じ位置でも，速度が違えばその後の運動は違う．
- 位置 $q$ と速度 $\dot q$ の組が状態量になる．
- 一般に，自由度 $N$ の機械系の状態量は，位置 $N$ 個と速度 $N$ 個の計 $2N$ 個．

### 状態空間と相図

- **状態空間**（相空間）：状態量を座標軸とする空間．バネの系では，横軸が $q$，縦軸が $\dot q$ の平面（相平面）．ある時刻の状態は，状態空間の1点で表される．
- **軌道**：時間とともに状態が動いて，状態空間に描く曲線．
- **相図**：状態空間に，いろいろな初期値から出る軌道を描いた図．時刻は軸に現れない．

![時間応答と相図](figures/fig01-02_phase_portrait.png)

- (a) 時間応答：横軸が時刻．1つの初期値から出る運動を， $q$ と $\dot q$ の2本の曲線で表す．
- (b) 相図：(a) の運動は，原点に巻きつく1本の軌道（青）になる．ほかの初期値から出る軌道（灰色）も，同じ図に描ける．

### 状態方程式

状態量を並べたベクトル $x \in \mathbb{R}^n$ を使って，運動方程式を**1階の連立微分方程式**に書き直したものを状態方程式と呼ぶ．

$$
\dot x = f(x)
$$

右辺が時刻 $t$ を陽に含まない系を**自律系**と呼ぶ．この講義では自律系だけを扱う．SLIP も受動歩行も，時刻で決まる外からの入力がなく，身体と環境だけで運動が決まるからである．

### 例：減衰バネ振動系

$x_1 = q$， $x_2 = \dot q$ と置く． $\dot x_1 = \dot q = x_2$， $\dot x_2 = \ddot q = -(k/m)q - (c/m)\dot q$ だから，

$$
\frac{d}{dt}\begin{pmatrix} x_1 \\
x_2 \end{pmatrix}
= \begin{pmatrix} x_2 \\
-\dfrac{k}{m}x_1 - \dfrac{c}{m}x_2 \end{pmatrix}
$$

2階の方程式1本が，1階の方程式2本になった．

### 幾何学的な見方

- $f(x)$ は，状態空間の各点に「そこからどちらへ，どれだけの速さで動くか」を表す矢印を与える（**ベクトル場**）．上の相図の矢印は，その向きを示している．
- 軌道は，矢印に沿って動く点が描く曲線である．
- $f$ が滑らかなら，1つの初期値から出る解はただ1つに決まる（解の一意性）．したがって，**異なる軌道は交わらない**．

### コラム1　決定論的なのに予測できない：カオス

状態方程式は，初期値が決まれば未来がただ1つに決まる．それでも，長期の予測が事実上できない系がある．ローレンツ系（Lorenz 1963）はその代表である．

$$
\dot x = \sigma(y - x), \qquad \dot y = x(\rho - z) - y, \qquad \dot z = xy - \beta z
$$

![ローレンツ系](figures/fig01-02_lorenz.png)

- (a) 軌道は有界な領域にとどまるが，平衡点にも周期軌道にも落ち着かない．
- (b)(c) 初期値を $10^{-8}$ だけずらした2本の解は，距離が指数関数的に広がり， $t \approx 30$ でまったく別の運動になる（**初期値鋭敏性**）．
- 軌道が交わらないという制約のため，連続時間の自律系では，状態量が3個以上ないとカオスは起きない．

第9・10回で，受動歩行に現れるカオスを扱う．

---

## ② 定常状態と平衡点

### 定義

状態が時間変化しない点，すなわち

$$
f(x^\ast) = 0
$$

を満たす点 $x^\ast$ を**平衡点**と呼ぶ（固定点，不動点とも呼ぶ）． $x(0) = x^\ast$ から出発した解は，ずっと $x^\ast$ にとどまる．これが最も単純な**定常状態**である．

### 例：減衰バネ振動系

$f(x^\ast) = 0$ を成分で書くと，

$$
x_2^\ast = 0, \qquad -\frac{k}{m}x_1^\ast - \frac{c}{m}x_2^\ast = 0
$$

よって $x^\ast = (0, 0)$．バネが自然長で，質点が止まっている状態である．

### 注意

- 非線形の系では，平衡点は複数ありうる（③の振り子）．
- 平衡点を求めることは，連立の代数方程式 $f(x) = 0$ を解くことである．微分方程式を解く必要はない．
- 歩行や走行は周期運動であり，平衡点ではない．しかし第3回以降で，周期運動を「1歩ごとの状態を次の1歩の状態に移す写像」の固定点として扱う．そこでも，今日の手順（固定点を求め，線形化し，固有値を調べる）をそのまま使う．

---

## ③ 線形化

### 考え方

平衡点から少しだけずれた状態は，その後どうなるか．ずれを $\delta x = x - x^\ast$ と置く． $x^\ast$ は定数だから，

$$
\frac{d}{dt}\delta x = \dot x = f(x^\ast + \delta x)
$$

右辺を $x^\ast$ のまわりでテイラー展開する．第 $i$ 成分は

$$
f_i(x^\ast + \delta x) = \underbrace{f_i(x^\ast)}_{= 0} + \sum_{j=1}^{n} \frac{\partial f_i}{\partial x_j}(x^\ast)\delta x_j + O\left(\lVert \delta x \rVert^2\right)
$$

最後の項は，ずれの2次以上の項である．ずれが十分小さいとしてこれを捨てると，**線形の**微分方程式が得られる．

$$
\frac{d}{dt}\delta x = A\delta x, \qquad
A = \frac{\partial f}{\partial x}(x^\ast) =
\begin{pmatrix}
\dfrac{\partial f_1}{\partial x_1} & \cdots & \dfrac{\partial f_1}{\partial x_n} \\
\vdots & & \vdots \\
\dfrac{\partial f_n}{\partial x_1} & \cdots & \dfrac{\partial f_n}{\partial x_n}
\end{pmatrix}_{x = x^\ast}
$$

$A$ を**ヤコビ行列**と呼ぶ． $i$ 行 $j$ 列の成分は $\partial f_i / \partial x_j$ で，平衡点での値を入れる．

### 例1：減衰バネ振動系

$f_1 = x_2$， $f_2 = -(k/m)x_1 - (c/m)x_2$ だから，

$$
A = \begin{pmatrix} 0 & 1 \\
-k/m & -c/m \end{pmatrix}
$$

もともと線形の系なので，線形化しても同じ式になる（ $\dot x = Ax$）．

### 例2：減衰のある振り子（非線形の例）

長さ $l$ の振り子の，鉛直下向きからの角度を $\theta$ とする． $\gamma > 0$ は減衰の係数である．

$$
\ddot\theta + \gamma\dot\theta + \frac{g}{l}\sin\theta = 0
$$

$x_1 = \theta$， $x_2 = \dot\theta$ と置くと，

$$
f(x) = \begin{pmatrix} x_2 \\
-\dfrac{g}{l}\sin x_1 - \gamma x_2 \end{pmatrix}
$$

平衡点は $x_2 = 0$ かつ $\sin x_1 = 0$ から， $(0, 0)$（真下）と $(\pi, 0)$（真上）の2つ．ヤコビ行列は

$$
\frac{\partial f}{\partial x} = \begin{pmatrix} 0 & 1 \\
-\dfrac{g}{l}\cos x_1 & -\gamma \end{pmatrix}
$$

である．真下の平衡点での値を $A_{\mathrm{down}}$，真上の平衡点での値を $A_{\mathrm{up}}$ と書くと，

$$
A_{\mathrm{down}} = \begin{pmatrix} 0 & 1 \\
-g/l & -\gamma \end{pmatrix}, \qquad
A_{\mathrm{up}} = \begin{pmatrix} 0 & 1 \\
+g/l & -\gamma \end{pmatrix}
$$

- 同じ系でも，平衡点ごとに $A$ は違う．
- $A_{\mathrm{down}}$ は，減衰バネ振動系の $A$ で $k/m \to g/l$， $c/m \to \gamma$ と置き換えたものと同じである．安定な平衡点の近くでは，1自由度の機械系はどれも減衰バネ振動系に見える．⑤でこの系を詳しく調べるのはそのためである．

---

## ④ 固有値と平衡点の安定性

### 安定性の定義

自律系 $\dot x = f(x)$ の平衡点 $x^\ast$ について，状態空間での距離 $\lVert x - x^\ast \rVert$ を使って，次のように定義する．

![安定性の定義](figures/fig01-02_stability.png)

- **リアプノフ安定**（Lyapunov stable．単に「安定」とも言う）：任意の $\varepsilon > 0$ に対して，次を満たす $R > 0$ が存在する．
  - $\lVert x(0) - x^\ast \rVert < R$ を満たすすべての初期値について，すべての $t \geq 0$ で $\lVert x(t) - x^\ast \rVert < \varepsilon$ となる．
  - 言い換えると，「平衡点から $\varepsilon$ 以上は離れたくない」という範囲を先にどれだけ小さく決めても，十分近く（ $R$ 以内）から出発すれば，解はその範囲から出ない（図の左）．
- **吸引的**（attracting）：次を満たす $\delta > 0$ が存在する．
  - $\lVert x(0) - x^\ast \rVert < \delta$ を満たすすべての初期値について， $t \to \infty$ で $x(t) \to x^\ast$ となる．
- **漸近安定**（asymptotically stable）：リアプノフ安定かつ吸引的（図の中央）．
- **大域的漸近安定**（globally asymptotically stable）：漸近安定で，さらに，すべての初期値について $t \to \infty$ で $x(t) \to x^\ast$ となる．
- **不安定**（unstable）：リアプノフ安定でない（図の右）．ある $\varepsilon$ について，どれだけ近くから出発しても， $\varepsilon$ の範囲の外に出る解がある．

2つの性質は別物である．

- リアプノフ安定だが吸引的でない例：減衰のないバネ（ $c = 0$）．軌道は平衡点のまわりの閉曲線を回り続け，近づきも離れもしない（**中立安定**と呼ぶ）．
- 吸引的だがリアプノフ安定でない例：円周上の系 $\dot\theta = 1 - \cos\theta$．すべての軌道が $\theta^\ast = 0$ に引き込まれるが，わずかに正の側から出発した軌道は，円周をほぼ1周してから $\theta^\ast$ に戻る．「いつかは戻る」だけでは，漸近安定とは言わない．

### 線形の方程式の解

$\dfrac{d}{dt}\delta x = A\delta x$ に， $\delta x(t) = e^{\lambda t}v$（ $v$ は定数ベクトル）の形の解を仮定して代入する．

$$
\lambda e^{\lambda t}v = A e^{\lambda t}v \quad\Longrightarrow\quad Av = \lambda v
$$

つまり， $\lambda$ は $A$ の**固有値**， $v$ は**固有ベクトル**である．固有値は特性方程式

$$
\det(\lambda I - A) = 0
$$

の根として求まる． $A$ が $n$ 本の1次独立な固有ベクトル $v_1, \dots, v_n$ を持つとき，一般解は

$$
\delta x(t) = \sum_{i=1}^{n} c_i e^{\lambda_i t} v_i
$$

で，係数 $c_i$ は初期値 $\delta x(0) = \sum_i c_i v_i$ から決まる．

固有値を $\lambda_i = \sigma_i + i\omega_i$ と書くと， $e^{\lambda_i t} = e^{\sigma_i t}(\cos\omega_i t + i\sin\omega_i t)$ だから，各項の大きさは $e^{\sigma_i t}$ である．**大きくなるか小さくなるかは，固有値の実部の符号だけで決まる．**

（固有ベクトルが $n$ 本そろわない場合は $t^k e^{\lambda_i t}$ の形の項が加わるが，以下の結論は変わらない．）

### 安定判別

> 平衡点 $x^\ast$ でのヤコビ行列 $A$ の固有値を $\lambda_1, \dots, \lambda_n$ とする．
>
> 1. すべての固有値で $\mathrm{Re}\ \lambda_i < 0$ ならば， $x^\ast$ は漸近安定．
> 2. $\mathrm{Re}\ \lambda_i > 0$ の固有値が1つでもあれば， $x^\ast$ は不安定．
> 3. 実部が正の固有値がなく，実部が 0 の固有値があるときは，線形化だけでは判定できない．

1と2は，線形化で捨てた2次以上の項があっても，もとの非線形の系について成り立つ．3の例： $\dot x = -x^3$ と $\dot x = +x^3$ は，どちらも $x^\ast = 0$ で $A = 0$（固有値 0）だが，前者は漸近安定，後者は不安定である．

**例：振り子の真上の平衡点**　 $A_{\mathrm{up}}$ の特性方程式は $\lambda^2 + \gamma\lambda - g/l = 0$ で，

$$
\lambda = \frac{-\gamma \pm \sqrt{\gamma^2 + 4g/l}}{2}
$$

ルートの中は $\gamma^2$ より大きいので，固有値は正と負が1つずつになる．真上の平衡点は，減衰をどれだけ大きくしても不安定である（コラム2の鞍点）．

### 制御工学の「極」との対応

入力 $u$ と出力 $y$ を持つ線形システム $\dot x = Ax + Bu$， $y = Cx$ の伝達関数は

$$
G(s) = C(sI - A)^{-1}B = \frac{C\ \mathrm{adj}(sI - A)\ B}{\det(sI - A)}
$$

である．分母は $A$ の特性多項式そのものだから，**伝達関数の極は $A$ の固有値である**（分子と打ち消し合うものを除く）．

| 制御工学 | 力学系 |
|---|---|
| 極 | ヤコビ行列の固有値 |
| 極がすべて左半平面にある | すべての固有値の実部が負（漸近安定） |
| 極が右半平面にある | 実部が正の固有値がある（不安定） |

減衰バネ振動系で，質点に加える力を入力，変位を出力とすると $G(s) = \dfrac{1}{ms^2 + cs + k}$ で，分母は⑤の特性方程式と一致する．

### コラム2　固有値の虚部は何を決めるか

実部は「縮むか広がるか」を決める．虚部は「振動するかどうか」を決める．

$A$ が実行列なら，複素数の固有値は共役の組 $\sigma \pm i\omega$ で現れ，対応する解は

$$
e^{\sigma t}(a\cos\omega t + b\sin\omega t)
$$

の形になる．振動の周期は $2\pi/\omega$，振幅は1周期ごとに $e^{2\pi\sigma/\omega}$ 倍になる．

状態量が2個のときの分類：

| 固有値 | 軌道の形 | 名前 | 安定性 |
|---|---|---|---|
| 実数で，2つとも負 | 振動せずに近づく | 安定ノード（stable node） | 漸近安定 |
| 複素数で，実部が負 | 回りながら近づく | 安定スパイラル（stable spiral） | 漸近安定 |
| 純虚数 | 同じ閉曲線を回り続ける | センター（center） | 線形の系ではリアプノフ安定だが吸引的でない（中立安定） |
| 複素数で，実部が正 | 回りながら離れる | 不安定スパイラル（unstable spiral） | 不安定 |
| 実数で，2つとも正 | 振動せずに離れる | 不安定ノード（unstable node） | 不安定 |
| 実数で，正と負が1つずつ | ある方向から近づき，別の方向へ離れる | 鞍点（サドル点，saddle point） | 不安定 |

固有値が重根のときは，固有ベクトルの本数によって，スターノード（2本）か縮退ノード（degenerate node，1本）になる．安定性は，ほかと同じく固有値の符号で決まる．

2行2列の行列では，特性方程式は $\lambda^2 - (\mathrm{tr}A)\lambda + \det A = 0$ である．固有値を求めなくても，次のように判定できる．

- 漸近安定になる条件： $\mathrm{tr}A < 0$ かつ $\det A > 0$
- 振動する条件： $(\mathrm{tr}A)^2 < 4\det A$

---

## ⑤ 例：減衰バネ振動系の平衡点と安定性

①から④の手順を，最初から最後まで通す．

**手順1　状態方程式**（①）

$$
\dot x = Ax, \qquad A = \begin{pmatrix} 0 & 1 \\
-k/m & -c/m \end{pmatrix}, \qquad x = \begin{pmatrix} q \\
\dot q \end{pmatrix}
$$

**手順2　平衡点**（②）　 $\det A = k/m \neq 0$ なので， $Ax^\ast = 0$ の解は $x^\ast = (0, 0)$ だけである．

**手順3　線形化**（③）　ヤコビ行列は $A$ そのもの．

**手順4　固有値**（④）

$$
\det(\lambda I - A) = \det\begin{pmatrix} \lambda & -1 \\
k/m & \lambda + c/m \end{pmatrix}
= \lambda^2 + \frac{c}{m}\lambda + \frac{k}{m} = 0
$$

$$
\lambda = \frac{-c \pm \sqrt{c^2 - 4mk}}{2m}
$$

固有角振動数 $\omega_n = \sqrt{k/m}$ と減衰比 $\zeta = \dfrac{c}{2\sqrt{mk}}$ を使うと，

$$
\lambda = \omega_n\left(-\zeta \pm \sqrt{\zeta^2 - 1}\right)
$$

**手順5　判定**　 $\mathrm{tr}A = -c/m$， $\det A = k/m > 0$ だから，**平衡点が漸近安定になる条件は $c > 0$** である．振動するかどうかは，ルートの中の符号（ $c$ と $2\sqrt{mk}$ の大小）で決まる．

| 条件 | 固有値 | 応答 | 平衡点の名前 | $m = k = 1$ での数値例 |
|---|---|---|---|---|
| $c > 2\sqrt{mk}$（過減衰） | 負の実数が2つ | 振動せずに減衰 | 安定ノード | $c = 4$： $-3.732,\ -0.268$ |
| $c = 2\sqrt{mk}$（臨界減衰） | 負の実数の重根 $-\omega_n$ | 振動せずに減衰．最も速く収束 | 安定ノード（縮退ノード） | $c = 2$： $-1,\ -1$ |
| $0 < c < 2\sqrt{mk}$（不足減衰） | 複素数，実部が負 | 振動しながら減衰 | 安定スパイラル | $c = 0.5$： $-0.25 \pm 0.968i$ |
| $c = 0$ | 純虚数 $\pm i\omega_n$ | 減衰しない振動 | センター | $\pm i$ |
| $-2\sqrt{mk} < c < 0$（負の減衰） | 複素数，実部が正 | 振動しながら発散 | 不安定スパイラル | $c = -0.2$： $0.1 \pm 0.995i$ |
| $c < -2\sqrt{mk}$（負の減衰） | 正の実数が2つ | 振動せずに発散 | 不安定ノード | $c = -4$： $3.732,\ 0.268$ |

$k > 0$ である限り $\det A > 0$ なので，鞍点にはならない．バネが復元力ではなく，ずれを広げる向きに働く場合（ $k < 0$．振り子の真上の平衡点に当たる）は $\det A < 0$ となり，固有値は正と負が1つずつで，**鞍点（サドル点）**になる．

![減衰バネ振動系の固有値，時間応答，相図](figures/fig01-02_msd_response.png)

不足減衰のときの解は， $\omega_d = \omega_n\sqrt{1 - \zeta^2}$ として

$$
q(t) = e^{-\zeta\omega_n t}\left( q_0\cos\omega_d t + \frac{\dot q_0 + \zeta\omega_n q_0}{\omega_d}\sin\omega_d t \right)
$$

である．指数の $-\zeta\omega_n$ が固有値の実部， $\omega_d$ が虚部になっている．

**エネルギーによる確認**　力学的エネルギー $E = \tfrac{1}{2}m\dot q^2 + \tfrac{1}{2}kq^2$ を時間で微分し，運動方程式を使うと，

$$
\dot E = \dot q(m\ddot q + kq) = -c\dot q^2
$$

$c > 0$ ならエネルギーは減り続け， $c = 0$ なら一定， $c < 0$ なら増え続ける．固有値による判定と一致する．

**身体性との関係**　 $k$ と $c$ は身体の物理的な性質（バネの硬さ，粘性）である．この系には制御器もセンサもないが，平衡点は漸近安定で，収束の速さと振動の周期は $m$， $c$， $k$ だけで決まる．安定性という機能を，身体が担っている．

---

## ⑥ 数値解法：オイラー法とルンゲ・クッタ法

非線形の状態方程式は，一般には手で解けない．そこで，時間刻み $\Delta t$ ごとの時刻 $t_n = n\Delta t$ での近似値 $x_n \approx x(t_n)$ を，順に計算する．

### オイラー法

解をテイラー展開する．

$$
x(t + \Delta t) = x(t) + \Delta t\ \dot x(t) + \frac{\Delta t^2}{2}\ddot x(t) + \cdots = x(t) + \Delta t\ f(x(t)) + O(\Delta t^2)
$$

$\Delta t^2$ 以上の項を捨てると，

$$
x_{n+1} = x_n + \Delta t\ f(x_n)
$$

今の状態での傾き $f(x_n)$ のまま， $\Delta t$ だけ進む方法である．誤差は $\Delta t$ に比例する（**1次精度**）．

### 4次のルンゲ・クッタ法（RK4）

1ステップの中で $f$ を4回計算し，重みを付けて平均する．

$$
\begin{aligned}
k_1 &= f(x_n) \\
k_2 &= f\left(x_n + \tfrac{\Delta t}{2}k_1\right) \\
k_3 &= f\left(x_n + \tfrac{\Delta t}{2}k_2\right) \\
k_4 &= f\left(x_n + \Delta t\ k_3\right) \\
x_{n+1} &= x_n + \tfrac{\Delta t}{6}\left(k_1 + 2k_2 + 2k_3 + k_4\right)
\end{aligned}
$$

誤差は $\Delta t^4$ に比例する（**4次精度**）．同じ $\Delta t$ なら，オイラー法よりはるかに正確である．

### 注意：数値解は発散することがある

オイラー法では，もとの系の解が発散しないのに，数値解が発散することがある．下の図は，減衰のないバネ（ $c = 0$）の例である．

![オイラー法と RK4 の比較](figures/fig01-02_euler_vs_rk4.png)

**数値解が発散したとき，それが系の性質なのか，解法のせいなのかを区別しなければならない．**

2つの解法の違いは，演習問題(2)で確かめる．

### 実用上の指針

- オイラー法は，仕組みを理解するためのもの．解析にはルンゲ・クッタ法を使う．
- 結果が怪しいときは，時間刻みを小さくして，結果が変わらないことを確かめる．
- 参考：Python には `scipy.integrate.solve_ivp` がある．時間刻みを自動で調整するルンゲ・クッタ法（既定は `RK45`）で，精度は `rtol` と `atol` で指定する．既定値（`rtol=1e-3`）は粗いので，小さくして使う．

---

## ⑦ 演習：Colab による減衰バネ振動系のシミュレーション

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/amby-1/BiomimeticsClass-2026/blob/main/%E5%85%AC%E9%96%8B%E7%94%A8/ex00_mass_spring_damper.ipynb)

上のボタンを押すと，演習0のノートブック [ex00_mass_spring_damper.ipynb](ex00_mass_spring_damper.ipynb) が Colab で開く．「ファイル」→「ドライブにコピーを保存」で自分用のコピーを作ってから実行する．演習0は，レポートの提出は不要である．

| 演習問題 | 内容 | 対応 |
|---|---|---|
| (0) | 運動方程式を，1階の微分方程式に変換する | ① |
| (1) | オイラー法と4次のルンゲ・クッタ法を実装する（プログラムの穴埋め） | ⑥ |
| (2) | 精度の確認．単振動（ $c = 0$）で， $t = 1$ での数値解を厳密解と比べる．時間刻みを変えて誤差を測り，両対数グラフで2つの解法を比べる | ⑥ |
| (3) | ダンパ係数 $c$ を変えて，固有値と安定性の対応を確かめる（固有値，時間応答，相図） | ④，⑤ |

<details>
<summary>結果の目安</summary>

- **(1)**　 $m = 1$， $c = 0.5$， $k = 1$，初期値 $(q, v) = (1, 0)$ の厳密解は $q(20) = 0.00672$．ルンゲ・クッタ法は，3通りの $\Delta t$ のどれでもこの値になる．オイラー法は， $\Delta t = 0.1$ で 0.01339， $\Delta t = 0.01$ で 0.00724， $\Delta t = 0.001$ で 0.00677．
- **(2)**　両対数グラフの傾きは，オイラー法が約 1，ルンゲ・クッタ法が約 4． $\Delta t = 0.1$ のオイラー法の振幅は， $t = 20$ で約 2.7 倍になる．
- **(3)**　固有値は⑤の表と同じになる． $c = 0$ では，相図の軌道が閉曲線（円）になる（センター）．

</details>

---

# まとめ

**身体性入門**

- 生物の運動機能の多くは，身体と，身体に近い神経回路に外注されている．
- ひと昔前のロボットは身体のダイナミクスを打ち消し，最近のロボットはそれを使う．
- 身体性：知的な振る舞いは，脳内の計算だけでなく，身体の物理構造と環境との相互作用を通じて創発する，という立場．
- システムの物理的形態自体が情報処理や制御タスクに貢献することを，Morphological Computation と呼ぶ．設計の理論はまだ確立していない．

**力学系の基礎**：平衡点の安定性を調べる手順

1. 運動方程式を状態方程式 $\dot x = f(x)$ に書き直す．
2. $f(x^\ast) = 0$ を解いて，平衡点を求める．
3. 平衡点でヤコビ行列 $A = \dfrac{\partial f}{\partial x}(x^\ast)$ を計算する．
4. $A$ の固有値を求める．すべての実部が負なら漸近安定，正のものがあれば不安定．虚部があれば振動する．
5. 数値積分で確かめる．解法と時間刻みによる誤差に注意する．

**次回（第3・4回）**　SLIP モデル．バネ1本と質点で，走行を表す．今日の手順を，周期運動に拡張する．

---

# 参考文献

**身体性，Morphological Computation**

- 大脇 大・福原 洸・増田 容一『身体性知能とシステム・制御』コロナ社，2025年．
- R. Pfeifer, F. Iida, G. Gómez, "Morphological computation for adaptive behavior and cognition," *International Congress Series* **1291**, 22–29 (2006).

**生物**

- D. N. Beal, F. S. Hover, M. S. Triantafyllou, J. C. Liao, G. V. Lauder, "Passive propulsion in vortex wakes," *Journal of Fluid Mechanics* **549**, 385–402 (2006).
- M. L. Shik, F. V. Severin, G. N. Orlovskii, "Control of walking and running by means of electrical stimulation of the mid-brain," *Biophysics* **11**, 756–765 (1966).
- K. Yasui, T. Kano, E. M. Standen, H. Aonuma, A. J. Ijspeert, A. Ishiguro, "Decoding the essential interplay between central and peripheral control in adaptive locomotion of amphibious centipedes," *Scientific Reports* **9**, 18288 (2019).
- K. Jayaram, R. J. Full, "Cockroaches traverse crevices, crawl rapidly in confined spaces, and inspire a soft, legged robot," *PNAS* **113**, E950–E957 (2016).

**ロボット**

- S. Collins, A. Ruina, R. Tedrake, M. Wisse, "Efficient bipedal robots based on passive-dynamic walkers," *Science* **307**, 1082–1085 (2005).
- T. McGeer, "Passive dynamic walking," *International Journal of Robotics Research* **9**, 62–82 (1990).
- E. Brown et al., "Universal robotic gripper based on the jamming of granular material," *PNAS* **107**, 18809–18814 (2010).
- M. Wehner et al., "An integrated design and fabrication strategy for entirely soft, autonomous robots," *Nature* **536**, 451–455 (2016).
- C. Hubicki et al., "ATRIAS: Design and validation of a tether-free 3D-capable spring-mass bipedal robot," *International Journal of Robotics Research* **35**, 1497–1521 (2016).
- A. Badri-Spröwitz et al., "BirdBot achieves energy-efficient gait with minimal control using avian-inspired leg clutching," *Science Robotics* **7**, eabg4055 (2022).

**力学系**

- S. H. Strogatz, *Nonlinear Dynamics and Chaos*, 2nd ed., Westview Press (2015).
- E. N. Lorenz, "Deterministic nonperiodic flow," *Journal of the Atmospheric Sciences* **20**, 130–141 (1963).
