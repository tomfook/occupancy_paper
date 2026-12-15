# Next Steps for Seat Occupancy Analysis

このファイルは、occupancy.Rmdに追加すべき分析内容を記録したものです。
分析は以下の順序で実施することを推奨します（詳細は「研究の評価と今後の方向性」）：

0. **Part 0**: 土台固め（誤りの修正、恒等式 $\mathrm{E}[Ocp]=\mathrm{E}[x]/(n\,p_D)$ を軸に再構成、自動検証）— ✅ 完了（2026-12-14）
1. **Part 1**: Single Queue Caseの一般4パラメータ分析（基礎的な理解）— ✅ 完了（2026-12-14）
2. **Part 2 → Part A**: Pre-grouping戦略の最適性条件の導出、一般 $n$ 席への拡張
3. **Part B**: 多列を平均報酬MDPとして解き直す
4. **Part C**: ロバスト性・実データ・関連研究

## 最新の進捗状況（2026-12-13）

### ✅ 今回完了したこと

1. **一般4パラメータ解の誤りを修正** - occupancy.Rmd の $\pi_2$, $\pi_3$, $Z$ と $N_D$ の係数 $a_1, a_0, b_1, b_0$ が $\pi T=\pi$ を満たしていなかったため、SymPyで解き直して差し替えた（残差0・成分和1を確認済み）。
2. **研究全体の評価** - 下記「研究の評価と今後の方向性」に記録。

### 🔍 今回見つかった未修正の問題

| # | 場所 | 問題 | 対応先 |
|---|------|------|--------|
| 1 | occupancy.Rmd「Pre-grouping Case」「Comparison」 | ✅ **修正済み（2026-12-13）**。全体満席率を「グループ到着割合」で加重平均していたが、正しい重みは「車両数の割合」。数値が変わった（下表） | Part 0, Step 0.2 |
| 2 | occupancy.Rmd「Single-Parameter Model」「Single-Rider Queue Case」 | ✅ **修正済み（2026-12-14）**。値は正しいが状態の並びが $(4,1,2,3)$ で、宣言した $\Sigma=\{1,2,3,4\}$ の順ではなかった。原因は、この2節だけ Interpretation B（次のグループが来た時点の着席数 $0$〜$3$）で書かれていたこと | Part 0, Step 0.3（旧Part 1.5） |
| 3 | occupancy.Rmd「Single-Rider Queue Case」 | ✅ **修正済み（2026-12-15）**。補正 $\mathrm{E}[Ocp](1+p_s)$ は上限1を超えうる式で、空席がある車両にしか乗れない構造を反映していなかった。恒等式で書き直した: 到着は Single-Parameter Model と同じ（$p_1=p$）で、単独客だけを専用キューに回すと、到着1グループあたりの車両数は $(1-p)\,p_D^{(2,3,4)}$（主キューは $p_D^{(2,3,4)}=11/12$）、$\mathrm{E}[Ocp_S]=\min\{1,\ 3(3-2p)/(11(1-p))\}$。主キューが出す空席は1グループあたり $2/3$ なので、$p\le 2/5$ なら全員が乗れ、それを超えると満席（単独ライダーの列は伸び続ける）。$p=1/20$ で $174/209\approx0.8325$（同じ客を単一キューに混ぜると $0.8213$、旧記載は $0.859$）。検証チャンクに、単独ライダーの列を入れたシミュレーションを足した（$p=1/20,\ 0.3,\ 0.45$）。**論文に入れていないもの**: Case A と単独ライダーの組み合わせ。主キュー1グループあたり $r$ 人の単独ライダーが来るとき $\min\{1,\ 1-(p_3-r)/(2(2-p_2))\}$ になることは、同じ数え方から出て、作業用のシミュレーションでは一致した（$p_2=p_3=p_4$、$r=1/19$ で式 $0.9158$、シミュレーション $0.9156$）。検証チャンクには入れていない | 本体は対応済み。Case A との組み合わせは Part A |
| 4 | R/sim_mnr.R `get_v` | 「現在の車両の乗車人数」を最大化しており、長期平均の最適化と一致するとは限らない（ディスパッチを起こしたグループが次の車両の初期状態になるため） | Part B |
| 5 | notes/mnr.Rmd, R/sim_mnr.R | 再現不可（`mnr_sim20240417.obj` がリポジトリにない、ライブラリ未ロード、source時に全グリッド計算が走る、`get_occupancy` が未正規化、状態図・状態ベクトルに誤記） | Part B |
| 6 | 論文全体 | 関連研究・参考文献なし、Conclusionが空、実データとの照合なし | Part C |

**事前グルーピングの正しい値**（$p_2=p_3=p_4=1/3$）:

| 戦略 | 修正前の記載 | 正しい値（修正後の記載） |
|------|---------------------|----------|
| Single Queue | 0.818 | 0.818 (9/11) |
| Case A | 0.917 | 0.900 (9/10) |
| Case B | 0.850 | 0.844 (27/32) |
| Case C | 0.833 | 0.844 (27/32) |

Case Aが最良という結論は残る。BとCはこの分布（$p_3=p_4$）では同率になるが、一般には同率ではない（$p_4<p_3$ ならB、$p_4>p_3$ ならCが上）。

### 💡 今回得られた重要な恒等式

$$
\mathrm{E}[Ocp] = \frac{\mathrm{E}[x]}{n\,p_D}, \qquad \mathrm{E}[x]=\sum_k k\,p_k
$$

（1ステップあたりの着席人数 ÷ 1ステップあたりのディスパッチ数 ÷ 席数）。一般4パラメータモデルで記号的に成立を確認済み。2席の結果、単一パラメータモデルの $\frac{3-2p}{4p_D}$ もこの特殊ケース。

帰結：
- **満席率の最大化 ＝ 1グループあたりのディスパッチ数 $p_D$ の最小化**
- 旧Step 1.3b（Expected Occupancyの解析解）は $\mathrm{E}[Ocp] = \dfrac{(p_1+2p_2+3p_3+4p_4)\,Z}{4\,N_D}$ の一行で済む
- 複数キューの全体満席率は、各キューのディスパッチ率を足すだけで正しく求まる：
  $\mathrm{E}[Ocp_{total}] = \dfrac{\mathrm{E}[x]}{n \sum_q w_q\, p_D^{(q)}}$（$w_q$ はキュー $q$ に入るグループの割合）

---

# 研究の評価と今後の方向性（2026-12-13）

## 評価

**総評**: 実務ツールとしては良いが、論文としては未完成。新規性の中心は、まだ手を付けていない多列と事前仕分けの側にある。

**強み**
- 問題設定が明確：現場の制約（FIFO、グループ不分割、先読み不可）がそのままモデルの仮定になっている
- 結果が運用判断に直結：シングルライダーや事前仕分けの効果を定量比較できる
- 構成の設計が丁寧：2席→4席、一般→簡略化の流れと記法の規律

**弱み**
- 解析式の誤りが複数残っていた（一般解 $\pi$、事前グルーピングの重み）。解析式を数値解・シミュレーションと突き合わせる仕組みがない
- 1列モデル自体は既知の可能性が高い：1列FIFOは離散サイズのオンライン・ビンパッキングにおける **Next-Fit** そのもので、マルコフ連鎖による平均性能解析は1980年代からある（Coffman・So・Hofri・Yao など）。サイズ別に仕分ける発想は **Harmonic** 系アルゴリズムと同型。※記憶ベースなので文献調査で要確認
- 上表の #3〜#6

## 今後の方向性（優先順）

```
Part 0: 土台固め（誤りの修正・恒等式を軸に再構成・自動検証）   ← ✅ 完了（2026-12-14）
  ↓
Part 1: Single Queue Caseの一般4パラメータ分析（数値分析・可視化）   ← ✅ 完了（2026-12-14）
  ↓
Part 2 → Part A: 事前仕分けの最適化（4席の三角図 → 一般n席での分割全列挙）
  ↓
Part B: 多列を平均報酬MDPとして解き直す
  ↓
Part C: ロバスト性・実データ・関連研究
```

### Part 0: 土台固め（✅ 完了 2026-12-14）

- **Step 0.1**: 恒等式 $\mathrm{E}[Ocp]=\mathrm{E}[x]/(n\,p_D)$ を「Expected Seat Occupancy」節で導入し、論文の軸に据える（✅ 導入は2026-12-13に完了。定常性 $\mathrm{E}[s_{i+1}]=\mathrm{E}[s_i]$ から導出）
  - ✅ **完了（2026-12-14）**: 一般4パラメータの「Expected Occupancy」節（"(to be analyzed)" だった）を、恒等式から $\mathrm{E}[Ocp] = \dfrac{\mathrm{E}[x]}{4\,p_D} = \dfrac{(p_1+2p_2+3p_3+4p_4)\,Z}{4\,N_D}$ で埋めた。$N_D$ と $Z$ は Dispatch Probability 節の多項式をそのまま使い、状態ごとの和は計算していない
  - 検証チャンクの `four_seat()` に2行追加: $\mathrm{E}[x]=p_1+2p_2+3p_3+4p_4$ と、上の式（参照値は定義どおりの和 $\frac{1}{p_D}\sum_j \pi_j \frac{j}{4} p_D(j)$ の数値解で、恒等式を経由しない）。5点で照合するので、チェック数は 334 → 344
  - あわせて、Dispatch Probability 節の末尾にあった「式の複雑さが単純化モデルの動機になる」という一文を、この節の末尾（Single-Parameter Model の直前）に移した
  - 本文には数値を載せていない（一般モデルの数値例は Part 1）。確認だけした値: グループサイズが1種類だけの場合、式は $k=1,2,4$ で $1$、$k=3$ で $3/4$ を返す。一様分布では $5/6$、$p=(0,\tfrac13,\tfrac13,\tfrac13)$ では $9/11$
- **Step 0.2**: ✅ **完了（2026-12-13）**。事前グルーピング Case A/B/C の全体満席率を、合算したディスパッチ確率 $p_D=\sum_q w_q\,p_D^{(q)}$ から $\mathrm{E}[x]/(4\,p_D)$ で出す形に修正し、Comparison の数値を 0.900 / 0.844 / 0.844 に更新した。あわせて Comparison に「Case A は $(p_2,p_3,p_4)$ のどんな分布でも最適」という主張と、B・C の優劣条件を追加した（下の Part 2 の注記を参照）。CLAUDE.md の「Multiple Queue Models」も修正済み
- **Step 0.3**: ✅ **完了（2026-12-14）**。Single-Parameter Model 節・Single-Rider Queue Case 節の状態の並びを $\{1,2,3,4\}$ に直した（旧Part 1.5参照）
  - 原因: この2節は Interpretation B（状態 $0$〜$3$ ＝次のグループが来た時点の着席数）で書かれていた。B の状態 $0$ は A の状態 $4$ にあたるので、並びが $(4,1,2,3)$、添字が $\pi_0,\dots,\pi_3$ になっていた
  - $T_D$ と重みベクトルも同じく B の表記だった。$T_D$ は列向きで、成分はディスパッチの回数（$2p_4$ は、サイズ4のグループが前の車両を出し、自分の車両も満席で出す分）。$p=1/20$ で $\pi$ と $T_D$ の列和の内積は $0.8828$、重みベクトルとの内積は $0.725=\mathrm{E}[x]/4$ で、$p_D$ で割れば $0.8213$ になる。つまり数値は合っていたが、行ベクトル・Interpretation A という本文の規約では読めず（$\pi T_D \mathbf{1}$ を書かれたとおりに計算すると $1.485$）、$\mathrm{E}[Ocp]$ の式は $p_D$ での割り算が抜けていた
  - 対応: $T_D$ と重みベクトルを削り、$p_D=\sum_j \pi_j\,p_D(j)$（$p_D(j)$ は Dispatch Probability 節のもの）と恒等式 $\mathrm{E}[Ocp]=\mathrm{E}[x]/(4\,p_D)$、$\mathrm{E}[x]=3-2p$ に置き換えた
  - 数値の修正: $p=1/20$ の $\pi$ は丸めがずれていた（$0.415$, $0.329$ は正しくは $0.414$, $0.328$）。3桁の $\pi$ から $p_D$ を計算し直すと $0.8817$ になり本文の値と合わないので、4桁 $(0.0207, 0.2363, 0.3285, 0.4145)$ で示した。$p_D$ の $0.8827$ は切り捨てで、正しい丸めは $0.8828$（厳密値 $0.88277$）
  - 検証チャンクに追加: Single-Parameter Model の $\pi$ の閉形式、$\mathrm{E}[x]=3-2p$、$p=1/20$ の $\pi$・$p_D$（状態ごとの和）・$\mathrm{E}[Ocp]$、印字した値どうしの再現、Single-Rider Queue Case の $\pi$。4桁で印字した値の許容誤差を $5\times10^{-5}$ に分けた（それまでは3桁と同じ $5\times10^{-4}$ で、$0.8827$ を通していた）
  - 手を付けていないもの: Single-Rider Queue Case の補正 $\mathrm{E}[Ocp](1+p_s)$（問題表の3。別の導出が要る）→ 2026-12-15 に書き直した（問題表の3）
- **Step 0.4**: ✅ **追加済み（2026-12-14）**。occupancy.Rmd の冒頭（`setup` の直後）に、出力を出さない `verification` チャンクを置いた。本文の閉形式を R に書き写し、(a) $T_{jk}$ の定義から組んだ行列の定常分布（連立一次方程式の数値解）、(b) 着席過程そのもののシミュレーション（種は固定、40 万グループ）と突き合わせ、不一致なら式の名前と値を出してレンダリングを止める
  - 対象: 二席の $T$・$\pi$・状態別の $p_D(j)$・$p_D$・$\mathrm{E}[Ocp]$、四席一般解の $T$・$\pi$・$Z$・$p_D=N_D/Z$・$\mathrm{E}[Ocp]=\mathrm{E}[x]\,Z/(4\,N_D)$（最後は Step 0.1 で追加）、恒等式、Single-Parameter Model の $p_D$ と $\mathrm{E}[Ocp]$、Case A/B/C の各キューと合算の $p_D$・$\mathrm{E}[Ocp]$、Comparison の差の式と参照分布の値
  - 未対象: 単独ライダーの補正 $\mathrm{E}[Ocp](1+p_s)$（2026-12-15 に $\mathrm{E}[Ocp_S]$ として書き直し、対象に入れた。問題表の3）。Single-Parameter Model と Single-Rider Queue Case の $\pi$ は Step 0.3 で追加した（2026-12-14）。$T_D$ と重みベクトルは本文から削ったので、対象から外れた
  - チャンクを入れる過程で見つかった本文の誤り: 二席の例の $p_D(0)=p_1+p_2=1$。一般式 $p_D(j)=\sum_{k=n-j+1}^{n}p_k$ では空和で 0 であり、空の車両にはどのグループも乗れるので 0 が正しい（$\pi_0=0$ なので $p_D$ と $\mathrm{E}[Ocp]$ の値は変わらない）。本文と照合を同じ編集で修正済み（2026-12-14）
  - チャンクが確かめるのは R への書き写しで、LaTeX そのものではない。本文の式を変えるときは、チャンクの式も同じ編集で変える（CLAUDE.md の「Verification Chunk」）

### Part A: 1列・一般n席の「最適な仕分け」問題

研究計画書（planning.Rmd）の第2の問題に直接答える。

- サイズ集合 $\{1,\ldots,n\}$ の分割を全列挙し（$n=4,5,6$ ならベル数は 15, 52, 203）、到着分布ごとにディスパッチ率最小の分割を求める
- Case A/B/C の手作業比較の一般化になる
- シングルライダーを「空席を埋める供給」として入れ直す（供給量に上限、満席率は1で頭打ち）
- 5人以上のグループ（必ず分割される）の分割ルールも選択肢として扱う
- notes/markov_nrow.Rmd の一般 $n$ の解析はここに統合

### Part B: 多列を平均報酬MDPとして解き直す

- 目的を「長期のディスパッチ率最小化」（＝満席率最大化）に置き、方策反復または線形計画で厳密解を出す
- 現行 `get_v`（車両ごとの最適化）の方策と比較し、差があるか確認
- Best-Fit などの単純ルールとの差を測る。差が小さければ「現場は単純ルールで十分」、大きければ閾値型の方策を抽出（計画書の「シンプルな戦略」への答え）
- sim_mnr.R / mnr.Rmd を再現可能にする（計算結果の保存・読込、ライブラリ、誤記の修正）

### Part C: ロバスト性・実データ・位置づけ

- 実績のグループサイズ分布で検証
- 分布の推定誤差に対する最適方策の感度
- 関連研究の節を追加（オンライン・ビンパッキング：Next-Fit, Harmonic, 離散サイズ分布の平均性能解析）
- Conclusion を書く
- キューを分けたときの待ち時間の公平性の検討

### 後回しにするもの

強化学習・メタ戦略。状態数が小さいので、分布を推定し直して解き直すだけで環境変化に追従でき、強化学習を使う理由が薄い。

---

## 過去の進捗状況（2025-11-16）

> **注（2026-12-13）**: この時点で導出した一般解 $\pi$ と $p_D$ の式は誤りを含んでおり、2026-12-13 に修正済み。以下は当時の記録。

### ✅ 今回完了したこと

1. **Dispatch Probabilityの解析解導出** - 一般4パラメータモデルでの $p_D$ を導出
2. **p1を含む多項式形式での表現** - $N_D = a_0 + a_1 p_1 + a_2 p_1^2 + a_3 p_1^3$ の形で整理
3. **ドキュメントへの追加** - occupancy.Rmdに「Dispatch Probability」セクションを新設
4. **設計判断の記録** - p1を消去せずに残すことで、Single-Rider Queue Case（p1=0）への移行を明確化

### 🔄 今回明らかになった設計の改善

**重要な設計判断**: 当初の計画では制約条件 $p_1 + p_2 + p_3 + p_4 = 1$ を使って $p_1$ を消去する予定だったが、**p1を残す形式に変更**。

理由：
- p1が式の複雑さの主要因であることが可視化される
- Single-Rider Queue Case（p1=0）で式が劇的に簡略化されることを示せる
- 論理的な流れ：General model → Single-Rider Queue が自然になる
- p1を消去すると、かえって式が複雑化する（p2, p3, p4の4次式になる）

### 📋 次のステップ

**最優先**: Part 1, Phase 1, Step 1.3b - Expected occupancy の解析解導出

こちらもp1を含む多項式形式で表現する。その後、Phase 2（数値分析の実装）に進む。

---

# Part 1: General Four-Parameter Analysis for Single Queue Case

> **書き直し（2026-12-14）**: この Part の計画は 2025-11 に書かれ、閉形式・恒等式・検証チャンクができる前の前提（固有ベクトルを毎回数値で求める4つの関数、解析解の節が無い構成）に立っていた。Part 0 の完了を受けて、いまの occupancy.Rmd に合わせて書き直した。旧計画の全文（R コードを含む）は git の履歴にある（`git log -- notes/NEXT_STEPS.md`、書き直し前の最後のコミットは `5602dda`）。

## 目的

四席・単一キューの一般モデル $(p_1, p_2, p_3, p_4)$ について、解析解のあとに**数値分析**（代表的な分布の表、パラメータ感度の図）を足す。

- 枠組みが任意の分布に使えることを、具体的な数値で示す
- 二席の例（一般 → 解析解 → 図）と同じ流れにする
- 単純化モデル（Single-Parameter Model）を、数値分析の結果を受けて導入する形にする

## いまの状態（2026-12-14）

**Part 1 は 2026-12-14 に完了した。** 下の「実施結果」を参照。以下の表と「決まっていること」「決めたこと」は、実施したとおりの記録である。

| 節（occupancy.Rmd） | 内容 | 状態 |
|---|---|---|
| State Space Definition / Transition Matrix | $\Sigma=\{1,2,3,4\}$、$T$ | ✅ |
| Stationary Distribution | $\pi$、$Z$ | ✅（2026-12-13 に誤りを修正） |
| Dispatch Probability | $p_D=N_D/Z$（$p_1$ の多項式） | ✅ |
| Expected Occupancy | $\mathrm{E}[Ocp]=\mathrm{E}[x]\,Z/(4\,N_D)$ | ✅（2026-12-14） |
| Numerical Analysis | 代表的な4分布の表、Fig.4（ヒートマップ）、最小値の議論、単純化モデルへの移行 | ✅（2026-12-14） |
| Single-Parameter Model | Fig.5（$p$ に対する曲線）を追加 | ✅（2026-12-14） |

設計判断（2025-11、維持）: $p_1$ を制約で消去せず、$N_D$ と $Z$ を $p_1$ の多項式として書く。$p_1=0$（単独ライダーを分けた場合）での簡略化が見えるため。

## 決まっていること

### 1. 数値は閉形式から計算する

旧計画は `get_transition_matrix` / `get_stationary` / `get_dispatch_prob` / `get_occupancy` の4関数を setup チャンクに書き、固有ベクトルから毎回 $\pi$ を求める形だった。これはやめる。

- 本文の閉形式（$Z$、$N_D$ の係数、$\mathrm{E}[Ocp]=\mathrm{E}[x]\,Z/(4\,N_D)$）を R の関数1つ（例: `four_seat_occupancy(p)`、$p_D$ と $\mathrm{E}[Ocp]$ を返す）にして、表と図はすべてそこから作る
- 理由: 定常分布の数値計算は、検証チャンクの `single_row()` が既に持っている。同じ計算を2か所に置かない。閉形式から作れば「解析解があるので任意の分布をすぐ評価できる」という論文の筋と合う
- 置き場所: `verification` チャンクの先頭、`local()` の外。setup チャンクに置くと、検証チャンクだけを実行するコマンド（CLAUDE.md の Verification Chunk）では setup が走らず、照合が「関数が無い」で止まる。`local()` の外に置けば、単体実行でも照合でき、あとのチャンクからも呼べる（2026-12-14 に小さな Rmd で確認）

### 2. 検証チャンクに同じ編集で足す

- 上の関数を、`single_row()` の数値解と数点で照合する（係数の書き写しが2か所になるので、片方だけ直す誤りを止める）
- 本文に印字する表の値は、1つずつ照合する。許容誤差は桁数ごと（3桁なら `tol_print`、4桁なら `tol_print4`）
- 印字した中間値（$p_D$）から印字した結果（$\mathrm{E}[Ocp]$）が再現できる桁数で載せる（Step 0.3 の教訓）

### 3. 古い記述を持ち込まない

- 行番号での参照は書かない（節の名前で指す）
- `Matrix` パッケージは不要（旧計画のコードでも使っていなかった）。`dplyr` も、表1つのためには要らない
- レンダリングは `rmarkdown::render("occupancy.Rmd", output_dir = "output")`。`DiagrammeR` は 2026-12-14 に入れたので、無効化なしで通る
- 図は ggplot2（CLAUDE.md の Visualization Guidelines）

## 決めたこと（2026-12-14）

論文の見せ方の4点。A は勧めた案と違う側が選ばれた。

- **A. 節の構成**: 親見出し「General Four-Parameter Model」を作り、その下に Stationary Distribution、Dispatch Probability、Expected Occupancy、Numerical Analysis を置く。State Space Definition と Transition Matrix は親見出しの前、Single-Parameter Model 以降は親見出しと同じ深さのまま（もともと同じ深さなので、動かすのは解析解の3節を1段下げることだけ）
- **B. 単純化モデルへの移行**: 数値分析の節の末尾に、結果を受けた動機の段落を1つ書き、同じ趣旨の既存の2文（Stationary Distribution の末尾、Expected Occupancy の末尾）を削る
- **C. 代表的な分布**: 混合の4つを主の表にする — Uniform (0.25, 0.25, 0.25, 0.25)、Singles-heavy (0.60, 0.20, 0.10, 0.10)、Pairs-heavy (0.10, 0.60, 0.20, 0.10)、Large groups (0.10, 0.20, 0.30, 0.40)。列は $p_1,\dots,p_4$、$\mathrm{E}[x]$、$p_D$、$\mathrm{E}[Ocp]$。単一サイズの4通り（$p_k=1$）は、式の点検として別に短く示す（$k=1,2,4$ で $1$、$k=3$ で $3/4$）
- **D. 図**: 一般モデルの節には $(p_1,p_4)$ のヒートマップ（$p_2=p_3$）1枚だけ。$p_1$ に対する曲線（$p_2=p_3=p_4$）は Single-Parameter Model の節に移す。$p_4$ を固定した曲線の束は省く。$p_2=p_3$ という切り方の理由を本文に書く

## 実施結果（2026-12-14）

- 節の構成: 「General Four-Parameter Model」の下に Stationary Distribution / Dispatch Probability / Expected Occupancy / Numerical Analysis。同じ趣旨の動機の文は2か所とも削り、Numerical Analysis の末尾の段落にまとめた。Single-Parameter Model の書き出しは「To isolate the effect of single guests, …」に変えた
- 関数: `four_seat_closed_form(p)`（$\mathrm{E}[x]$、$p_D$、$\mathrm{E}[Ocp]$ を返す）と `four_seat_examples` を `verification` チャンクの先頭、`local()` の外に置いた。表（`fourseattable`）と図（`fourseatheatmap`、`fourseatoneparameter`）はすべてここから計算する
- 表: $p_D$ は4桁、$\mathrm{E}[Ocp]$ は3桁。3桁どうしだと Large groups の行で、印字した $p_D$ から $\mathrm{E}[Ocp]$ が再現できない（$0.842$ になる。正しくは $0.841$）。値は Uniform $0.833$、Singles-heavy $0.871$、Pairs-heavy $0.835$、Large groups $0.841$
- 検証チャンク: 344 → 379 項目。関数と数値解の照合、表の各行、本文に引いた値、Fig.4 の角と最小値、辺 $p_1+p_4=1$ の谷、全体の最小値、Fig.5 の単調性
- **旧計画の見込みと違った点（2つ）**:
  - 「サイズ3だけが最悪（$0.75$）」ではない。全体の最小は辺 $p_1=p_4=0$ 上の $p_2=\sqrt5-2\approx0.236$ で $(5+\sqrt5)/10\approx0.724$。サイズ2のあとにサイズ3が来ると、半分空の車両が出るため。この辺の上では式が Case C の $\mathrm{E}[Ocp_{2,3}]$ と一致する。全体の最小であることは、刻み $0.02$ の格子探索で確かめただけで、証明はしていない
  - 「単独客は満席率を下げる」ではない。4つの分布では Singles-heavy が最高で、Single-Parameter Model の $\mathrm{E}[Ocp]$ は $p$ について単調増加（$9/11$ から $1$）。二席の場合（$p_1=0.5$ で最小）とは形が違う
- Fig.4 の断面（$p_2=p_3$）は単調ではない: 辺 $p_1+p_4=1$ で $p_1\approx0.56$ のとき約 $0.813$ まで下がる
- 確認: チャンク単体 379 項目、変異テスト6件（関数の係数・$\mathrm{E}[x]$・分母、本文の $0.871$・$0.813$・$0.724$）が正しいラベルで停止、完全なレンダリング（終了コード 0）、表は出力の HTML から読み、図2枚（Fig.4、Fig.5）は画像で確認。表の分布そのもの（`four_seat_examples`）を変えても照合は止まらない（表は計算で作っており、本文に分布の値を書き写していないため）

## 手順（実施済み）

1. A〜D を決める（✅ 2026-12-14）
2. `verification` チャンクの先頭（`local()` の外）に閉形式の関数を足し、同じチャンクの中で数値解と照合する（この時点でチャンク単体を実行して通す）
3. 代表的な分布の表を足す（印字する値の照合を同じ編集で）
4. 図を足す。レンダリングして、図を実際に見る（終了コード 0 だけでは図が出たことにならない）
5. 数値結果の解釈と、単純化モデルへの移行の段落を書く（B）
6. 完全なレンダリング、`Verification passed` の件数の確認、CRLF の確認

## Part 1 のあと

- 旧 Part 2（Case A/B/C のどれが最適かを三角図で調べる）は、2026-12-13 に解析的に決着した（Comparison 節。Case A が任意の $(p_2,p_3,p_4)$ で最適、B と C は $p_3$ と $p_4$ の大小で決まる）。**Part 1 は Part 2 の前提ではなくなった**
- 分布によって最適な仕分けが変わるのは、単独ライダーを含む場合（$p_1>0$）と席数が多い場合で、Part A で扱う。Part 1 の一般モデルの関数は、そこでの単一キューの基準値になる
- Part A の前に文献確認（`docs/NEXT_STEPS.md` の項目）

---

# Part 1.5: Single-Parameter Model Section の表記修正（✅ 対応済み 2026-12-14）

> **対応済み（2026-12-14）**: Part 0, Step 0.3 で修正した。以下は当時の計画の記録で、行番号と一部の数値は古い。実際の修正では、$p=1/20$ の $\pi$ を4桁 $(0.0207, 0.2363, 0.3285, 0.4145)$ で示した（下の $0.329$, $0.415$ は丸めのずれで、3桁なら $0.328$, $0.414$）。検証タスク（一般解との整合）は、検証チャンクが両方の閉形式を同じ数値解と毎回照合することで代えている。

## 問題点

occupancy.Rmdの「Single-Parameter Model」セクション（行367-397周辺）に表記の不備がある：

### 1. ベクトル表記の不統一（行372-377）
- 定常分布$\pi$が縦ベクトル（column vector）で記述されている
- 他のセクション（General Four-Parameter Model）では横ベクトル（row vector）で統一されている
- CLAUDE.mdでも行ベクトル表記が推奨されている

**修正すべき箇所**：
```markdown
$$
\pi = \frac{1}{6(p+1)(2p^2-p+2)}\begin{pmatrix}
  2p^2+2p+5\\
  2p^3+2p^2+5p\\
  4p^3+4p^2-2p+3\\
  6p^3-2p^2+p+4
  \end{pmatrix}
$$
```

を横ベクトル表記に変更：
```markdown
$$
\pi = \frac{1}{6(p+1)(2p^2-p+2)}(2p^2+2p+5,\, 2p^3+2p^2+5p,\, 4p^3+4p^2-2p+3,\, 6p^3-2p^2+p+4)
$$
```

または
```markdown
$$
\pi = (\pi_1, \pi_2, \pi_3, \pi_4)
$$
where
$$
\begin{align}
\pi_1 &= \frac{2p^2+2p+5}{6(p+1)(2p^2-p+2)}\\
\pi_2 &= \frac{2p^3+2p^2+5p}{6(p+1)(2p^2-p+2)}\\
\pi_3 &= \frac{4p^3+4p^2-2p+3}{6(p+1)(2p^2-p+2)}\\
\pi_4 &= \frac{6p^3-2p^2+p+4}{6(p+1)(2p^2-p+2)}
\end{align}
$$
```

> **訂正（2026-12-13）**: この節の定常分布は成分の並びが $(\pi_4, \pi_1, \pi_2, \pi_3)$ になっている。表記や添字を変えるだけでは誤りで、**成分の並べ替えが必要**。上の「修正すべき箇所」の横ベクトル案も並べ替え前のものなので、正しくは
> $$
> \pi = \frac{1}{6(p+1)(2p^2-p+2)}\left(2p^3+2p^2+5p,\ 4p^3+4p^2-2p+3,\ 6p^3-2p^2+p+4,\ 2p^2+2p+5\right)
> $$
> （SymPyで確認済み）。$p_D$ と $\mathrm{E}[Ocp]$ の式は正しい。Single-Rider Queue Case の $\pi=(0.417, 0, 0.25, 0.333)$ も同じ旧順序で、正しくは $(0, 0.25, 0.333, 0.417)$。$T_D$ と重みベクトルは、確認の結果、同じく Interpretation B（列向き）の表記だった（2026-12-14。Part 0, Step 0.3 に記録）。

### 2. 状態インデックスの誤り（行397）
- 数値例で$\pi_0, \pi_1, \pi_2, \pi_3$というインデックスが使われている
- しかし状態空間は$\{1,2,3,4\}$と定義されているため、正しくは$\pi_1, \pi_2, \pi_3, \pi_4$
- 添字の付け替えだけでなく、値も $(0.021, 0.236, 0.329, 0.415)$ の順に並べ替える

**修正すべき箇所**：
```markdown
$$
\pi = \begin{pmatrix}\pi_0 & \pi_1 & \pi_2 & \pi_3\end{pmatrix}= \begin{pmatrix}0.415 & 0.021 & 0.236 & 0.329\end{pmatrix}.
$$
```

を

```markdown
$$
\pi = (\pi_1, \pi_2, \pi_3, \pi_4) = (0.021, 0.236, 0.329, 0.415)
$$
```

に修正。

### 3. 検証タスク（オプション）
- Single-Parameter Modelの解析解が、General Four-Parameter Modelの解に$p_1=p, p_2=p_3=p_4=(1-p)/3$を代入したものと一致するか検証
- 整合性の確認により、両方の解析が正しいことを保証

## 優先度

- Part 1（一般分析の追加）およびPart 2（最適性分析）よりも優先度は低い
- ドキュメント全体の表記統一のため、時間があれば対応すべき
- 特に論文として公開する前には修正が必要

---

# Part 2: General Distribution Analysis for Optimal Pre-grouping Strategy

## 分析の目的

> **注記（2026-12-13）: この Part の問いは決着した。** 4席・シングル除外（$p_1=0$）では、Case A が任意の $(p_2,p_3,p_4)$ で最適である。サイズ3・4は必ず1台を単独で使い、サイズ2はサイズ2同士でしか相乗りできないので、どんな着席方針でも1組あたり $p_3+p_4+p_2/2$ 台が下限になり、Case A はこれを達成する。差は $p_D^{\mathrm{B}}-p_D^{\mathrm{A}}=\frac{p_2p_4}{2(2p_2+p_4)}$、$p_D^{\mathrm{C}}-p_D^{\mathrm{A}}=\frac{p_2p_3}{2(2p_2+p_3)}$、$p_D^{\mathrm{B}}-p_D^{\mathrm{C}}=\frac{p_2^2(p_4-p_3)}{(2p_2+p_3)(2p_2+p_4)}$（SymPyで確認済み、occupancy.Rmd の Comparison 節に記載済み）。したがって以下の「最適領域の導出」「三角図で領域を塗り分ける」計画は、領域が1つしかないので不要になった。三角図を描くなら、塗り分けではなく Single Queue に対する Case A の改善幅の等高線が意味を持つ。仕分けが自明でなくなるのは $p_1>0$ または一般 $n$ 席の場合で、それは Part A の対象。以下の本文は経緯として残す。

一般的な到着分布 $(p_2, p_3, p_4)$（制約: $p_2+p_3+p_4=1$）の下で、Case A, B, Cのうちどれが最適かを決定する条件を導出する。

**前提条件**（当時の記述。2026-12-14: 問いが決着したので、Part 1 は前提ではなくなった）: Part 1（Single Queue Caseの一般分析）が完了していること。これにより、pre-groupingの効果をSingle Queue Caseとの比較で明確に示せる。

現在のComparisonセクションでは $p_2=p_3=p_4=1/3$ の特定ケースのみを分析しているが、これを任意の到着分布に拡張する。

**注**: この分析では、single riders (p1) は別途single-rider queueで処理されるため、$p_1=0$ として $p_2+p_3+p_4=1$ を仮定する。

## 期待占有率の式（2026-12-13 訂正）

> **訂正**: occupancy.Rmd に記載の全体満席率（各キューの満席率をグループ到着割合で加重平均）は誤り。満席率は総ゲスト数÷総提供席数なので、各キューの**ディスパッチ率を足して**から恒等式 $\mathrm{E}[Ocp]=\mathrm{E}[x]/(n\,d)$ を使う。occupancy.Rmd 側の修正は Part 0, Step 0.2。

共通：$\mathrm{E}[x] = 2p_2+3p_3+4p_4$、$d$ は1グループあたりのディスパッチ数、$g(p)=\dfrac{1+p-p^2}{1+p}$（2サイズ混合キューのディスパッチ確率）として
$$
\mathrm{E}[Ocp] = \frac{2p_2+3p_3+4p_4}{4\,d}
$$

### Case A (Separating Size-2)
$$
d_A = \frac{p_2}{2} + p_3 + p_4
$$

### Case B (Separating Size-3)
$$
d_B = p_3 + (p_2+p_4)\, g(p), \quad p=\frac{p_2}{p_2+p_4}
$$

### Case C (Separating Size-4)
$$
d_C = p_4 + (p_2+p_3)\, g(p), \quad p=\frac{p_2}{p_2+p_3}
$$

検算（$p_2=p_3=p_4=1/3$）：$d_A=5/6$, $d_B=d_C=8/9$ より $\mathrm{E}[Ocp_A]=0.900$, $\mathrm{E}[Ocp_B]=\mathrm{E}[Ocp_C]=27/32\approx0.844$。

## アプローチ

### 1. 最適性条件の導出

**Step 1**: Case AとCase Bの比較
- $\mathrm{E}[Ocp_A] > \mathrm{E}[Ocp_B]$ となる条件を導出
- $(p_2, p_3, p_4)$ 空間での境界線を求める

**Step 2**: Case AとCase Cの比較
- $\mathrm{E}[Ocp_A] > \mathrm{E}[Ocp_C]$ となる条件を導出

**Step 3**: Case BとCase Cの比較
- $\mathrm{E}[Ocp_B] > \mathrm{E}[Ocp_C]$ となる条件を導出

**Step 4**: 3つの領域の特定
- Case Aが最適な領域
- Case Bが最適な領域
- Case Cが最適な領域

### 2. 可視化

**三角図（Ternary plot）**を作成：
- 頂点: $(p_2, p_3, p_4) = (1,0,0), (0,1,0), (0,0,1)$
- 色分けで各戦略が最適な領域を表示
- R の `ggtern` パッケージを使用

**実装方法**:
```r
library(ggtern)
library(dplyr)

# Create grid in ternary space
resolution <- 100
grid <- expand.grid(
  p2 = seq(0, 1, length.out = resolution),
  p3 = seq(0, 1, length.out = resolution)
) %>%
  mutate(p4 = 1 - p2 - p3) %>%
  filter(p4 >= 0, p4 <= 1)

# Calculate occupancy for each case
# E[Ocp] = E[x] / (4 * d), d = dispatches per group (sum over queues)
g <- function(p) (1 + p - p^2) / (1 + p)  # dispatch prob. of a two-size mixed queue
mean_size <- function(p2, p3, p4) 2*p2 + 3*p3 + 4*p4

calc_ocp_A <- function(p2, p3, p4) {
  d <- p2 / 2 + p3 + p4
  mean_size(p2, p3, p4) / (4 * d)
}

calc_ocp_B <- function(p2, p3, p4) {
  d <- p3 + if (p2 + p4 == 0) 0 else (p2 + p4) * g(p2 / (p2 + p4))
  mean_size(p2, p3, p4) / (4 * d)
}

calc_ocp_C <- function(p2, p3, p4) {
  d <- p4 + if (p2 + p3 == 0) 0 else (p2 + p3) * g(p2 / (p2 + p3))
  mean_size(p2, p3, p4) / (4 * d)
}

grid <- grid %>%
  rowwise() %>%
  mutate(
    Ocp_A = calc_ocp_A(p2, p3, p4),
    Ocp_B = calc_ocp_B(p2, p3, p4),
    Ocp_C = calc_ocp_C(p2, p3, p4),
    max_ocp = max(Ocp_A, Ocp_B, Ocp_C),
    optimal_case = case_when(
      Ocp_A >= Ocp_B & Ocp_A >= Ocp_C ~ "Case A",
      Ocp_B >= Ocp_A & Ocp_B >= Ocp_C ~ "Case B",
      TRUE ~ "Case C"
    )
  ) %>%
  ungroup()

# Ternary plot
ggtern(grid, aes(x = p2, y = p3, z = p4, color = optimal_case)) +
  geom_point(size = 0.5) +
  scale_color_manual(values = c("Case A" = "blue", "Case B" = "red", "Case C" = "green")) +
  labs(title = "Optimal Pre-grouping Strategy by Arrival Distribution",
       x = expression(p[2]),
       y = expression(p[3]),
       z = expression(p[4]),
       color = "Optimal Strategy") +
  theme_minimal()
```

### 3. 解析的 vs 数値的アプローチ

#### 解析的アプローチ
- Case Aの式はシンプル（線形）
- Case B, Cは複雑（有理関数）
- 不等式を解いて境界線を求める（可能であれば）
- 数学的洞察が得られる

#### 数値的アプローチ（推奨）
- $(p_2, p_3)$ グリッド上で全ケースの期待占有率を計算（$p_4=1-p_2-p_3$）
- 各点で最大値を取る戦略を特定
- より実装が簡単で確実
- 複雑な式でも対応可能

### 4. ドキュメントへの追加

**場所**: `occupancy.Rmd` の Comparison of Pre-grouping Strategiesセクション内に新しいサブセクションを追加

```markdown
#### Comparison at Reference Distribution (p2=p3=p4=1/3)

(既存の内容 - occupancy.Rmd:550-577)

#### General Distribution Analysis

To understand which pre-grouping strategy is optimal for arbitrary arrival distributions, we analyze the expected occupancy across the entire $(p_2, p_3, p_4)$ parameter space.

(三角図とその解釈)

```{r ternary_optimal_strategy, fig.width=7, fig.height=6}
# Rコードで三角図を生成
```

The ternary plot reveals:
- **Case A dominates** when ...
- **Case B is optimal** when ...
- **Case C performs best** when ...

This analysis allows operators to select the optimal pre-grouping strategy based on their attraction's actual guest arrival distribution.
```

## 実装ステップ

### Task 1: Case B, Cの式を$(p_2, p_3, p_4)$のみで表現
- パラメータ $p$ を消去して、直接 $(p_2, p_3, p_4)$ で表現
- 関数として実装（上記のcalc_ocp_B, calc_ocp_C）
- エッジケース（分母がゼロ）の処理

### Task 2: 数値計算の実装
- Ternary space でのグリッド生成
- 各点で3つのケースのoccupancyを計算
- 最大値を与える戦略を特定

### Task 3: 三角図を作成
```r
```{r ternary_optimal_strategy, fig.width=7, fig.height=6}
library(ggtern)
# (上記のコード)
```
```

### Task 4: 追加分析（オプション）
- Occupancy差のヒートマップ（例: Ocp_A - Ocp_B）
- 境界線付近での感度分析
- Single Queue Caseとの比較を三角図上に重ねる

### Task 5: 境界条件の解析的検討（可能なら）
- 特別なケース（境界上、頂点）での解析
- 数値結果の検証
- 数学的洞察の抽出

**例**: 満席率の比較はディスパッチ率 $d$ の比較に帰着する（$d$ が小さいほど良い）：
- $d_A = 1 - p_2/2$ は線形
- $d_A < d_B \iff$ などの不等式は $g(p)$ を含む有理式の比較になる
- Case Aは空席がサイズ3の車両にしか生じない（$\mathrm{E}[Ocp_A] = 1 - \frac{p_3}{4 d_A}$）
- Case Bは $p_3=1$ で最適（E[Ocp]=0.75）
- Case Cは $p_4=1$ で最適（E[Ocp]=1.0）

### Task 6: 結果の解釈とドキュメントへの追加
- どのような分布でどの戦略が最適か
- 境界線の意味
- 実務への示唆
- Single Queue Caseからの改善幅の分析

## 期待される結果

### 予想される領域
- **Case Aが最適**: $p_2$ が大きい場合（サイズ2のペアリングが効率的）
  - $d_A = 1 - p_2/2$ が最小
- **Case Bが最適**: $p_3$ が支配的な場合（ただし単独0.75の制約あり、領域は限定的と予想）
  - $p_3 \to 1$ で E[Ocp] → 0.75
- **Case Cが最適**: $p_4$ が大きい場合（完璧な占有率1.0）
  - $p_4 \to 1$ で E[Ocp] → 1.0

### 特殊ケースの確認（数値計算での検証）
- $(p_2, p_3, p_4) = (1/3, 1/3, 1/3)$: Case A最適 ✓（E[Ocp]=0.900。B, Cは同率0.844）
- $(1, 0, 0)$: Case A最適（E[Ocp]=1.0）
- $(0, 1, 0)$: Case B最適（E[Ocp]=0.75）
- $(0, 0, 1)$: Case C最適（E[Ocp]=1.0）
- $(0.5, 0.5, 0)$: Case A vs C の境界付近
- $(0, 0.5, 0.5)$: Case B vs C の境界付近

### Single Queue Caseとの比較
Part 1の分析結果を用いて、各pre-grouping戦略の改善効果を定量化：
- "Uniform distribution (p2=p3=p4=1/3)では、Single Queue (E[Ocp]=0.818)からCase A (E[Ocp]=0.900)への変更で約10%改善"
- 改善幅の分布依存性を三角図で可視化

## 参考文献・ツール

### R Packages
- `ggtern` - ternary plot作成（必須）
- `dplyr` - データ処理
- `ggplot2` - 基本的な可視化

### インストール
```r
# ggtern may require special installation
install.packages("ggtern")
```

## メモ

- この分析により、実際のアトラクションの到着分布データから最適なpre-grouping戦略を選択できるようになる
- 境界領域付近では複数の戦略が同等の性能を持つ可能性がある
- Single-rider queueとの組み合わせ効果も考慮できる（追加分析）
- **Part 1の完了が前提**（当時の記述。2026-12-14: 前提ではなくなった）: Single Queue Caseの一般分析があれば、pre-groupingの改善効果がより明確になる

---

# 実施優先順位まとめ

## 推奨される実施順序

0. **Part 0: 土台固め**（2026-12-13 追加、✅ 2026-12-14 完了）
   - 理由: 事前グルーピングの数値など結論に影響する誤りが残っている。恒等式を軸にすると以降の分析が単純になる
   - 詳細: 冒頭の「研究の評価と今後の方向性」参照。Part 2 の後は Part A → B → C に進む

1. **Part 1: Single Queue Caseの一般4パラメータ分析**（✅ 2026-12-14 完了）
   - 理由: 基礎的な理解、ドキュメント構造との整合性
   - 解析解と数値分析の両方が入った（上の Part 1 の「実施結果」を参照）

2. **Part 2: Pre-grouping戦略の最適性条件の導出**（✅ 2026-12-13 に解析的に決着。三角図は不要になった。残る問いは Part A）
   - 理由（当時）: Part 1の結果を活用してpre-groupingの効果を明確化
   - 期間: 中程度（三角図作成と解釈）
   - 難易度: 中（ggternパッケージの習得が必要）

## 両Partの関連性

> **更新（2026-12-14）**: Part 2 の問いは Part 1 を待たずに決着した（2026-12-13）ので、下の図の依存関係は成り立たなくなった。Part 1 の結果（一般モデルの単一キューの値）は、Part A で仕分けの効果を測る基準として使う。

```
Part 1: Single Queue Case分析（✅ 2026-12-14 完了）
  ↓ 単一キューの基準値
Part A: 単独ライダーを含む場合・一般n席での最適な仕分け
```

## 期待される最終成果

- 一般的な到着分布に対応した予測フレームワーク
- 数値例から解析的洞察への自然な流れ
- 運用戦略（single-rider, pre-grouping）の効果の定量化
- 実務での意思決定を支援する可視化ツール
- 学術的にも実務的にも価値のある研究成果
