# マップ表示形式・レンズ＆オーバーレイシステム仕様書 (Map Lens & Overlay System Specification)

本ドキュメントは、本作（4X SFターン制戦略＋多層ステアリング自動化＋二重スケール構造）における**マップ表示形式（ベース表現・プライマリレンズ・独立オーバーレイ・ビュープリセット）の設計、排他・同時使用ルール、ゲームシステム連動、およびBevy ECS実装仕様**を定義する基本仕様書です。

※リポジトリ内ドキュメント規則に従い、本ファイル内のリンクはすべてリポジトリ内相対パスで記載されています。

---

## 1. 設計思想と位置づけ

### 1.1 Civ方式とParadox方式の統合（3層ハイブリッド＋プリセット方式）

マップ表示のUIパラダイムには大きく2つの系譜が存在します。

- **Civilization（Civ6 / Civ:BE）方式**: 普段は標準地形でプレイし、都市計画や外交確認など特定タスクの瞬間だけ「完全排他のレンズ」へ一時的に切り替える方式。画面が整理され迷いにくい反面、複数要素の同時判断には不向きです。
- **Paradox（Stellaris / HOI4 / Vic3）方式**: ベースとなる面着色（マップモード）の上に、補給網・前線矢印・制空圏・特定軍種などのオーバーレイを自由に重ね合わせ、標準以外の表示状態のまま時間を進める方式。高度な状況把握が可能ですが、UIが煩雑になりやすい欠点があります。

本作はターン制ヘックスの体裁を持ちながら、内部シミュレーションは**「脱・都市中心のタイル地目開発」「多層ステアリング自動化（Level 0〜3）」「固定編成戦闘団と補給動脈」「エイリアン生態・瘴気圧力」「5段階索敵（戦場の霧）」**が密接に絡み合います。そのため、以下を両立する**3層ハイブリッド＋プリセット方式**を採用します。

1. **「面の着色」のみ完全排他、「線・枠・アイコン・ユニット表示」は複数同時使用可能**とする。
2. **よく使う組み合わせを「ビュープリセット」としてワンクリック切替**でき、切替後も個別のオーバーレイを自由に足し引きできる。
3. **プレイヤー操作に応じた「コンテキスト自動切替（一時オーバーライド）」**により、手動切替の手間を最小化する。

### 1.2 計画中システムとのコア関係

- **多層ステアリングUI（[`./STEERING_UI_FLOW.md`](./STEERING_UI_FLOW.md)）の「監査計器盤」**: 平常時は自動化（Level 0）に委任し、プレイヤーはマップレンズを組み合わせて異常（兵站枯渇・忠誠度低下・生態ヘイト上昇）を俯瞰監視し、必要箇所のみ Level 1〜3 介入へ移行します。
- **二重スケール構造（[`../GAME_DESIGN.md`](../GAME_DESIGN.md)）への適応**: 大戦略マップ（Overworld）と単一タイル戦術マップ（343サブタイル）では必要情報が異なるため、戦術マップ突入時は専用の戦術レンズセットへ自動移行します。
- **5段階索敵（[`./FOG_OF_WAR_AND_RECON_SYSTEM.md`](./FOG_OF_WAR_AND_RECON_SYSTEM.md)）との整合**: すべてのレンズおよびオーバーレイは索敵レベルに応じた情報減衰を受け、未探知情報の漏洩（情報チート）を防止します。

---

## 2. 視覚チャネル別4層構造（排他・併用ルール）

マップ描画を視覚チャネルごとに4層へ分離し、レイヤー間の視認性衝突を防ぎます。

| レイヤー | 描画チャネル | 選択方式 | 対象要素 | 主な役割 |
| :--- | :--- | :--- | :--- | :--- |
| **Layer 0: ベース表現** | 3D立体地形 / 2D戦略図 | **完全排他（単一）** | `Standard3D`, `Strategic2D` | 通常プレイの3D描写 vs 情報精査用のフラット2D戦略図 |
| **Layer 1: プライマリレンズ** | タイル表面の面着色・ヒートマップ | **完全排他（単一）** | `Terrain`, `Political`, `LandUse`, `Ecology`, `Logistics`, `Recon`, `Loyalty`, `Hydrology` | タイル面の面的分布・定量グラデーション（色濁り防止のため1種のみ） |
| **Layer 2: ネットワーク・範囲** | 辺ライン・矢印・外周リング | **複数同時ON可** | 国境・DMZ、河川・運河強調、補給動脈、作戦ベクトル、脅威・射程リング、隣接増援圏 | 空間的な接続関係・射程・境界の重ね合わせ |
| **Layer 3: 記号・ラベル・フィルタ** | グリッド・数値・ピン・部隊表示 | **複数同時ON可** | グリッド線（`G`）、産出（`Y`）、資源ピン、巣窟ピン、ユニット表示フィルタ | 定量確認およびマップ精査時の部隊退避 |

### 2.1 排他・衝突回避の補助ルール

1. **範囲系の面塗り禁止**: 2タイル長距離砲撃圏・防空圏・レーダー圏・隣接増援圏は同時表示される前提のため、タイル全面を塗らず**色と線種（実線・破線・点線）を分けた外周エッジ線**で表現します。
2. **数値ラベルの自動退避（Yield Suspend）**: `Logistics`（インフラ結合度）や `Loyalty`（忠誠度%）などタイル上に独自数値を描画するプライマリレンズが有効な間は、ユーザーの `show_yields` 設定値自体は保持したまま、産出ラベル（食料・生産等）を**一時的に自動非表示（Suspend）**にして文字被りを防ぎます。レンズを `Terrain` 等に戻すと元の設定通りに復帰します。
3. **スマート連動（Auto-Pair）**: 特定のプライマリレンズを手動選択した際、相性の良い Layer 2 オーバーレイを「仮ON」にします（例：`Logistics` 選択時に補給動脈ラインを仮ON）。仮ONされたオーバーレイはユーザー操作で個別にOFFへ変更できます。

```mermaid
flowchart TD
    L0["Layer 0: ベース表現（排他: Standard3D / Strategic2D）"] --> L1["Layer 1: プライマリレンズ（排他: 面着色 8種から1つ）"]
    L1 --> L2["Layer 2: ネットワーク・範囲（複数同時: 動脈・矢印・射程リング・境界）"]
    L2 --> L3["Layer 3: 記号・ラベル・フィルタ（複数同時: グリッド・産出・ピン・ユニット表示）"]
    L1 -.->|独自数値あり時は産出を一時退避| L3
    L1 -.->|スマート連動で関連線を仮ON| L2
```

---

## 3. Layer 1：大戦略プライマリレンズ詳細定義（全8種）

大戦略マップ（Overworld）で切り替える排他レンズは以下の8種です。

| ID | レンズ名 | 着色対象と視覚表現 | 自動仮ON推奨（Layer 2） | 主な対応仕様書 |
| :---: | :--- | :--- | :--- | :--- |
| `1` | **標準地形 (`Terrain`)** | バイオーム・標高・水域・瘴気の自然描写 | 国境・DMZ | [`../GAME_DESIGN.md`](../GAME_DESIGN.md) |
| `2` | **勢力・外交 (`Political`)** | 勢力領土色、外交態度（同盟青/敵対赤/属国斜線）、領土要求・DMZ | 国境・DMZ | [`./DIPLOMATIC_TREATY_AND_ESCALATION.md`](./DIPLOMATIC_TREATY_AND_ESCALATION.md) / [`./THIRD_PARTY_AND_TERRITORIAL_CLAIMS.md`](./THIRD_PARTY_AND_TERRITORIAL_CLAIMS.md) |
| `3` | **土地利用・開発 (`LandUse`)** | 地目4区分色（産業橙/採取黄/居住緑/軍事青灰）＋Tier 0〜4明度、公害・シナジー矢印 | 補給動脈、資源ピン | [`./LAND_USE_SYSTEM.md`](./LAND_USE_SYSTEM.md) |
| `4` | **生態・エイリアン (`Ecology`)** | 瘴気濃度グラデーション、巣窟4段階（Dormant〜Swarming）強調、刺激ヘイト・共生親和圏 | 巣窟ピン | [`./ALIEN_ECOLOGY_AND_NEST_SYSTEM.md`](./ALIEN_ECOLOGY_AND_NEST_SYSTEM.md) / [`../units/force/ALIEN_IMPLEMENTATION_AND_RECONQUEST_PLAN.md`](../units/force/ALIEN_IMPLEMENTATION_AND_RECONQUEST_PLAN.md) |
| `5` | **兵站・インフラ (`Logistics`)** | インフラ結合度（`0.0` 赤 〜 `1.0` 青）ヒートマップ、補給状態（Normal〜Exhausted）バッジ、移行ラグ混乱域 | 補給動脈 | [`../units/force/COMBAT_GROUP_LOGISTICS_INTEGRATION.md`](../units/force/COMBAT_GROUP_LOGISTICS_INTEGRATION.md) / [`../discussion/map_tile/concept_infrastructure_grid_and_transit_artery.md`](../discussion/map_tile/concept_infrastructure_grid_and_transit_artery.md) |
| `6` | **索敵・電子戦 (`Recon`)** | 5段階探知区分、レーダー/ソナー/衛星カバレッジ、ジャミング干渉域、エイリアン振動・胞子感知網 | 脅威・射程リング | [`./FOG_OF_WAR_AND_RECON_SYSTEM.md`](./FOG_OF_WAR_AND_RECON_SYSTEM.md) |
| `7` | **統治・忠誠度 (`Loyalty`)** | 忠誠度（緑〜赤）、独立派 vs 本国維持派の二極化パターン、集団逃亡・失踪者発生リスク帯 | 国境・DMZ | [`./REBELLION_AND_LOYALTY_DYNAMICS.md`](./REBELLION_AND_LOYALTY_DYNAMICS.md) |
| `8` | **水系・資源 (`Hydrology`)** | 塩分濃度4区分（淡水シアン/汽水青緑/海水濃青/塩湖紫白）、淡水灌漑可能域、未開発鉱脈強調 | 河川・運河強調、資源ピン | [`./WATER_AND_SALINITY_SYSTEM.md`](./WATER_AND_SALINITY_SYSTEM.md) / [`../discussion/industry_logistics/concept_mineral_resources_and_alien_concentration.md`](../discussion/industry_logistics/concept_mineral_resources_and_alien_concentration.md) |

---

## 4. Layer 2 & 3：独立オーバーレイ＆ユニット表示フィルタ

### 4.1 独立オーバーレイ項目（複数同時使用可）

| カテゴリ | フラグ名 | 描画内容と視覚ルール | 既存実装との関係 |
| :--- | :--- | :--- | :--- |
| **記号・補助** | `GRID` | ヘックスグリッド境界線（`G` キー） | [`../../src/map/types.rs`](../../src/map/types.rs) の `show_grid` を継承 |
| **記号・補助** | `YIELDS` | タイル産出アイコン・数値（`Y` キー、独自数値レンズ時は自動退避） | [`../../src/map/types.rs`](../../src/map/types.rs) の `show_yields` を継承 |
| **記号・補助** | `RESOURCES` | 戦略鉱脈・異星資源・未開発資源のマップピン | 新規拡張 |
| **記号・補助** | `NESTS_AND_POIS` | エイリアン巣窟（状態アイコン付き）・遺跡・失踪者拠点ピン | 新規拡張 |
| **境界・地形** | `BORDERS_AND_DMZ` | 勢力国境線・停戦ライン・非武装地帯（DMZ）ハッチング | 新規拡張 |
| **境界・地形** | `RIVERS_AND_CANALS` | 河川規模（`Minor`/`Major`/`Great`）と運河の太線ハイライト＋渡河ペナルティ記号 | `MapGrid.rivers` / `canals` を強調表示 |
| **ネットワーク** | `LOGISTICS_ARTERIES` | 舗装幹線・海路シーレーン（SLC）・空輸回廊の接続ラインとボトルネック警告 | [`../discussion/map_tile/concept_infrastructure_grid_and_transit_artery.md`](../discussion/map_tile/concept_infrastructure_grid_and_transit_artery.md) |
| **ネットワーク** | `MISSION_VECTORS` | 方面軍作戦進撃矢印（太さ＝投入軍団数）、防衛線、自律AI進出予定域 | [`./STEERING_UI_FLOW.md`](./STEERING_UI_FLOW.md) Level 2 連動 |
| **範囲リング** | `THREAT_AND_RANGES` | 2タイル長距離打撃圏（ミサイル軍団・戦艦・陸上戦艦）、制空/防空圏 | 破線・色分けエッジ線で描画 |
| **範囲リング** | `REINFORCEMENT_ZONE` | 戦闘発生タイルに参戦可能な隣接味方戦闘団の増援リンク線 | [`../GAME_DESIGN.md`](../GAME_DESIGN.md) 周辺増援ルール |

### 4.2 ユニット表示フィルタ（`UnitDisplayFilter`）

HOI4やStellarisの軍種フィルタと同様、多数の戦闘団が盤面に展開される中盤以降の視認性を確保するため、以下を独立制御します。

- **表示モード（`UnitDisplayMode`）**:
  - `Normal`: 通常表示
  - `Translucent`: ユニットを半透明化（背後の土地利用Tierやインフラ結合度を確認しながら部隊配置を見る用途）
  - `Hidden`: ユニット完全非表示（内政・地目開発・地形精査専用）
- **ドメイン別マスク（`UnitDomainMask`）**: `Normal` / `Translucent` 時に、**陸上軍団（Land） / 海上艦隊（Naval） / 航空戦闘団（Air）** の表示を個別にON/OFF可能にします。

### 4.3 同時使用が有効に機能する代表例

- **兵站絞首の監視**: `生態・エイリアン` レンズ ＋ `補給動脈` ＋ `作戦ベクトル` ＝ エイリアンの巣窟活性化が自軍の補給幹線や進撃軸を脅かしていないかを1画面で診断。
- **渡河・長距離火力計画**: `勢力・外交` レンズ ＋ `河川・運河強調` ＋ `脅威・射程リング` ＝ 停戦ラインや大河（`Great`）越しに2タイル砲撃が届く拠点と渡河リスクを同時確認。
- **脱・都市開発の精査**: `土地利用` レンズ ＋ `補給動脈` ＋ `ユニット非表示` ＝ 部隊アイコンに邪魔されず、隣接シナジーと道路網の接続を確認。

---

## 5. ビュープリセットとカスタムピン留め

個別チェックボックスを毎回操作する手間を省くため、**ワンクリックで一式を切り替えるプリセット**を用意します。プリセット適用後も、Layer 2/3 の各トグルは自由に上書き・微調整できます。

### 5.1 組み込み4プリセット

| プリセット名 | Layer 1 レンズ | 自動ONされる主なオーバーレイ | ユニット表示 | 主な利用シーン |
| :--- | :--- | :--- | :--- | :--- |
| **標準 (`Standard`)** | `Terrain` | `GRID`, `BORDERS_AND_DMZ` | `Normal` (全軍種) | 通常の探索・雰囲気重視の進行 |
| **作戦・軍事 (`MilitaryOps`)** | `Logistics`（直前レンズ維持も選択可） | `BORDERS_AND_DMZ`, `LOGISTICS_ARTERIES`, `MISSION_VECTORS`, `THREAT_AND_RANGES`, `RIVERS_AND_CANALS` | `Normal` (全軍種) | 戦争指揮・Level 2 作戦ベクトル描画・補給監視 |
| **内政・開発 (`DomesticDev`)** | `LandUse` | `GRID`, `LOGISTICS_ARTERIES`, `RESOURCES`, `RIVERS_AND_CANALS` | `Translucent` | 地目指定・Tier拡張・インフラ接続整備 |
| **生態・監視 (`EcologyWatch`)** | `Ecology` | `NESTS_AND_POIS`, `LOGISTICS_ARTERIES`, `BORDERS_AND_DMZ` | `Normal` | Level 0 自動運転中のエイリアン動向・瘴気拡大監視 |

### 5.2 カスタムプリセット（ピン留めスロット 2枠）

- プレイヤーは現在の「ベース表現 ＋ プライマリレンズ ＋ オーバーレイ群 ＋ ユニットフィルタ」の完全な組み合わせを **カスタムスロット 1 / 2** として保存・即時呼出できます。
- 「外交レンズ＋補給動脈＋作戦ベクトル」など、プレイヤーごとの好みの監視画面を維持したままターン送りできるパラドゲー的な快適性を提供します。

---

## 6. ゲームシステムとの連動仕様

### 6.1 多層ステアリングUI（自動化 Level 0〜3）との連動

[`./STEERING_UI_FLOW.md`](./STEERING_UI_FLOW.md) に定義された4段階介入において、マップ表示は「自律AIの判断結果の可視化」を担います。

- **Level 0（完全委任）監視**: プレイヤーは任意のプリセットのままターンを進め、異常色（兵站赤・忠誠度赤・生態警告色）が出た地域を発見します。
- **Level 1〜2 へのシームレス移行**: 異常を発見した地点から方面軍パネルや土地利用パネルを開くと、次項のコンテキスト自動切替が発火し、介入判断に必要な情報が即座に強調されます。

### 6.2 コンテキスト自動切替（一時オーバーライド）

操作モードに入った瞬間だけ `context_lens_override` および `context_overlay_boost` を適用し、操作完了または `Esc` キャンセルでユーザー設定へ自動復帰します。

| プレイヤーの操作コンテキスト | 一時適用されるレンズ / オーバーレイ | 解除条件 |
| :--- | :--- | :--- |
| **地目指定・開発コマンド中** | `LandUse` レンズ ＋ `RESOURCES` ＋ `RIVERS_AND_CANALS` | 開発確定 / キャンセル |
| **Level 2 作戦ベクトル描画中** | `LOGISTICS_ARTERIES` ＋ `MISSION_VECTORS` ＋ `REINFORCEMENT_ZONE` | 矢印確定 / キャンセル |
| **長距離打撃ユニット選択時** | `THREAT_AND_RANGES`（該当ユニットの2タイル射程リング強調） | 選択解除 |
| **ユニット移動モード中** | 選択兵科の移動コスト着色（二脚の道路破壊制約、大河渡河コスト等） | 移動確定 / `Esc` |

### 6.3 戦場の霧（5段階索敵）による情報減衰・チート防止

[`./FOG_OF_WAR_AND_RECON_SYSTEM.md`](./FOG_OF_WAR_AND_RECON_SYSTEM.md) の5段階探知状態に基づき、他勢力・中立・野生域に対するレンズ表示を以下の通り制限します。

| 探知状態 | `Terrain` / `Hydrology` | `Political` / `LandUse` | `Ecology` | `Logistics` / `Loyalty` / `Recon` |
| :--- | :--- | :--- | :--- | :--- |
| **1. 暗黒 (`TerraIncognita`)** | 完全マスク（未踏暗黒） | 完全マスク | 完全マスク | 完全マスク |
| **2. 地図記憶 (`Shrouded`)** | 地形・水系を低彩度で表示 | 過去の領土・既知地目のみ低彩度表示 | 過去に発見済みの巣窟位置のみ表示（状態更新なし） | 非表示（更新停止） |
| **3. 動体捕捉 (`Contact`)** | 地図記憶と同等 | 境界変動の気配のみ | 瘴気・移動反応を不確定シグネチャでぼかし表示 | 電子戦/ジャミング反応のみ表示 |
| **4. 視認 (`Visible`)** | リアルタイム表示 | 現在の領土・地目カテゴリ表示 | 瘴気濃度・巣窟段階を表示 | 補給状態の概略・通常探知網を表示 |
| **5. 完全走査 (`DeepScan`)** | リアルタイム表示 | Tier詳細・シナジー・公害まで全開示 | 刺激ヘイト数値・個体群構成まで全開示 | インフラ結合度・忠誠度・ステルス看破まで全開示 |

### 6.4 単一タイル戦術マップ（343サブタイル）専用レンズセット

単一タイル戦術マップへ突入した際は、大戦略レンズ（外交や忠誠度など）を一時退避し、戦術スケール専用の `TacticalLens` と戦術オーバーレイへ自動切り替えします。

- **戦術プライマリレンズ（排他）**:
  - `TacticalTerrain`（標準戦術地形）
  - `ElevationAndLos`（標高差・遮蔽物による視界LOS判定）
  - `CoverAndDefense`（遮蔽率・地形防御ボーナス）
  - `Trafficability`（車両・装輪・二脚歩行・徒歩ごとの走破性・泥濘コスト）
- **戦術オーバーレイ（複数同時可）**:
  - 盤外長距離砲撃のCEP（半数必中界）予測円、対空火網カバー範囲、観測班（FO）射撃支援リンク、隣接大戦略タイルからの増援進入ポイント。

### 6.5 ミニマップ連動（`MinimapLensMode`）

[`../../src/ui/minimap/mod.rs`](../../src/ui/minimap/mod.rs) で管理されるミニマップは、2つのモードを切り替え可能とします。

- **`SyncWithMain`（メイン同期）**: メイン画面で選択中の Layer 1 プライマリレンズをミニマップの色分けにも即座に反映します。
- **`Pinned(MapLens)`（固定ピン留め）**: メイン画面が「土地利用」や「兵站」を表示していても、ミニマップは常に「勢力・外交（`Political`）」や「生態（`Ecology`）」など指定レンズに固定し、大局を見失わないようにします。

---

## 7. UIレイアウトとキーボードショートカット定義

### 7.1 画面右下レンズドック＆凡例配置

既存のミニマップ領域の直上〜左横にコンパクトな「レンズドック」を配置し、`Terrain` 以外のレンズ選択時のみ凡例パネル（Legend）を動的展開します。

```text
                                          ┌───────────────────────────┐
                                          │ 凡例: 兵站・インフラ      │
                                          │ ■ 1.0 幹線完全結合        │
                                          │ ■ 0.5 準結合 / 制限補給   │
                                          │ ■ 0.0 孤立・枯渇          │
                                          └───────────────────────────┘
┌─────────────────────────────────────┐   ┌───────────────────────────┐
│ [標準] [軍事] [内政] [生態] [★1][★2]│   │       ミニマップ            │
├─────────────────────────────────────┤   │  [同期/固定: 勢力]        │
│ レンズ: [1地][2外][3土][4生][5兵]   │   │                           │
│         [6索][7忠][8水]  [2D/3D]   │   │                           │
├─────────────────────────────────────┤   │                           │
│ 重ね: [G網][Y産][資][巣][境][河]    │   │                           │
│       [動脈][矢印][射程][部隊:全▼]  │   │                           │
└─────────────────────────────────────┘   └───────────────────────────┘
```

### 7.2 キーボードショートカット（既存バインド非衝突設計）

[`../../src/map/input.rs`](../../src/map/input.rs) の既存バインド（`G`, `Y`, `C`, `F`, ユニット選択中の単キー、都市モーダル時の `1`〜`3`）および [`./STEERING_UI_FLOW.md`](./STEERING_UI_FLOW.md) の `F1` 予約と衝突しないよう、以下の通り割り当てます。

| 操作対象 | キー入力 | 有効コンテキスト・挙動 |
| :--- | :--- | :--- |
| **プライマリレンズ 1〜8** | `1` 〜 `8`（`Digit1`〜`Digit8`） | **通常マップ画面（モーダル非表示時）のみ**。同じキー再押しで `Terrain`（`1`）へ復帰 |
| **組み込みビュープリセット** | `F2` 〜 `F5` | `F2`:標準 / `F3`:軍事 / `F4`:内政 / `F5`:生態（`F1` はステアリング画面用に維持） |
| **カスタムプリセット** | `F6` / `F7` | 呼出（`Shift + F6` / `Shift + F7` で現在の組み合わせを上書き保存） |
| **グリッド表示切替** | `G` | 既存維持（Layer 3 `GRID` トグル） |
| **タイル産出表示切替** | `Y` | 既存維持（Layer 3 `YIELDS` トグル） |
| **資源 / 動脈 / 矢印 / 射程 / 水系** | `Alt + R` / `L` / `V` / `T` / `W` | Layer 2/3 各オーバーレイの個別トグル |
| **ユニット表示フィルタ巡回** | `Alt + U` | `Normal` → `Translucent` → `Hidden` → `Normal` |
| **ベース表現切替（3D ⇄ 2D）** | `Alt + M` | `Standard3D` ⇄ `Strategic2D` |

---

## 8. Bevy ECS 実装データ構造仕様 (Rust)

現行の [`../../src/map/types.rs`](../../src/map/types.rs) に定義されている `MapDisplaySettings` を以下のように拡張します。

```rust
use bevy::prelude::*;

/// Layer 0: ベースマップ表現（完全排他）
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Default, Reflect)]
pub enum BaseMapStyle {
    #[default]
    Standard3D,
    Strategic2D,
}

/// Layer 1: 大戦略プライマリレンズ（完全排他）
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Default, Reflect)]
pub enum MapLens {
    #[default]
    Terrain,    // 1: 標準地形
    Political,  // 2: 勢力・外交
    LandUse,    // 3: 土地利用・開発
    Ecology,    // 4: 生態・エイリアン
    Logistics,  // 5: 兵站・インフラ
    Recon,      // 6: 索敵・電子戦
    Loyalty,    // 7: 統治・忠誠度
    Hydrology,  // 8: 水系・資源
}

impl MapLens {
    /// タイル上に独自の数値を描画するため、産出ラベルを自動退避すべきか
    pub fn suppresses_yield_labels(&self) -> bool {
        matches!(self, Self::Logistics | Self::Loyalty | Self::LandUse)
    }
}

/// 単一タイル戦術マップ用の専用プライマリレンズ（完全排他）
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Default, Reflect)]
pub enum TacticalLens {
    #[default]
    TacticalTerrain,
    ElevationAndLos,
    CoverAndDefense,
    Trafficability,
}

/// Layer 2 & 3: 複数同時ON可能な独立オーバーレイ群
#[derive(Debug, Clone, Copy, PartialEq, Eq, Reflect)]
pub struct MapOverlayFlags {
    pub grid: bool,
    pub yields: bool,
    pub resources: bool,
    pub nests_and_pois: bool,
    pub borders_and_dmz: bool,
    pub rivers_and_canals: bool,
    pub logistics_arteries: bool,
    pub mission_vectors: bool,
    pub threat_and_ranges: bool,
    pub reinforcement_zone: bool,
}

impl Default for MapOverlayFlags {
    fn default() -> Self {
        Self {
            grid: true,
            yields: true,
            resources: true,
            nests_and_pois: true,
            borders_and_dmz: true,
            rivers_and_canals: false,
            logistics_arteries: false,
            mission_vectors: false,
            threat_and_ranges: false,
            reinforcement_zone: false,
        }
    }
}

impl MapOverlayFlags {
    /// 2つのフラグセットの論理和（コンテキストブースト合成用）
    pub fn merged_with(&self, boost: &Self) -> Self {
        Self {
            grid: self.grid || boost.grid,
            yields: self.yields || boost.yields,
            resources: self.resources || boost.resources,
            nests_and_pois: self.nests_and_pois || boost.nests_and_pois,
            borders_and_dmz: self.borders_and_dmz || boost.borders_and_dmz,
            rivers_and_canals: self.rivers_and_canals || boost.rivers_and_canals,
            logistics_arteries: self.logistics_arteries || boost.logistics_arteries,
            mission_vectors: self.mission_vectors || boost.mission_vectors,
            threat_and_ranges: self.threat_and_ranges || boost.threat_and_ranges,
            reinforcement_zone: self.reinforcement_zone || boost.reinforcement_zone,
        }
    }
}

/// ユニット表示モード
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Reflect)]
pub enum UnitDisplayMode {
    #[default]
    Normal,
    Translucent,
    Hidden,
}

/// 軍種別表示マスク
#[derive(Debug, Clone, Copy, PartialEq, Eq, Reflect)]
pub struct UnitDomainMask {
    pub land: bool,
    pub naval: bool,
    pub air: bool,
}

impl Default for UnitDomainMask {
    fn default() -> Self {
        Self { land: true, naval: true, air: true }
    }
}

/// ミニマップのレンズ連動モード
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Reflect)]
pub enum MinimapLensMode {
    #[default]
    SyncWithMain,
    Pinned(MapLens),
}

/// 保存可能なビュープリセット
#[derive(Debug, Clone, Copy, PartialEq, Eq, Reflect)]
pub struct MapViewPreset {
    pub base_style: BaseMapStyle,
    pub lens: MapLens,
    pub overlays: MapOverlayFlags,
    pub unit_mode: UnitDisplayMode,
    pub unit_domains: UnitDomainMask,
}

/// 統合マップ表示設定リソース（既存の MapDisplaySettings を置き換え・拡張）
#[derive(Resource, Debug, Clone, Reflect)]
pub struct MapDisplaySettings {
    pub base_style: BaseMapStyle,
    pub active_lens: MapLens,
    pub context_lens_override: Option<MapLens>,
    pub overlays: MapOverlayFlags,
    pub context_overlay_boost: Option<MapOverlayFlags>,
    pub unit_mode: UnitDisplayMode,
    pub unit_domains: UnitDomainMask,
    pub minimap_mode: MinimapLensMode,
    pub tactical_lens: TacticalLens,
    pub custom_presets: [Option<MapViewPreset>; 2],
}

impl MapDisplaySettings {
    /// コンテキスト一時切替を考慮した実効プライマリレンズ
    pub fn effective_lens(&self) -> MapLens {
        self.context_lens_override.unwrap_or(self.active_lens)
    }

    /// コンテキスト一時ブーストを合成した実効オーバーレイ
    pub fn effective_overlays(&self) -> MapOverlayFlags {
        match &self.context_overlay_boost {
            Some(boost) => self.overlays.merged_with(boost),
            None => self.overlays,
        }
    }

    /// 数値ラベル自動退避ルールを考慮した産出表示の実効値
    pub fn is_yields_effectively_visible(&self) -> bool {
        self.effective_overlays().yields && !self.effective_lens().suppresses_yield_labels()
    }
}
```

---

## 9. 段階的実装ロードマップ

現行コードベース（`src/map/` および `src/ui/minimap/`）の実装進捗に合わせた段階的導入計画です。

1. **Phase 1（既存データ直結の基盤実装）**:
   - `MapDisplaySettings` を上記構造へ拡張し、既存の `G`（グリッド）・`Y`（産出）の挙動を互換維持。
   - すでにデータが揃っている `Terrain` / `Political` / `Hydrology`（塩分・河川・運河）の3レンズと、`RIVERS_AND_CANALS` / `UnitDisplayMode`（通常・半透明・非表示）を実装。
   - ミニマップの `SyncWithMain` / `Pinned` 切替を実装。
2. **Phase 2（内政・生態・索敵連携）**:
   - `LandUse` / `Ecology` / `Recon` レンズ、5段階FoW情報減衰マトリクス、2タイル射程リング（`THREAT_AND_RANGES`）、およびコンテキスト一時切替（移動・長距離砲撃・開発）を実装。
3. **Phase 3（多層ステアリング・高度運用）**:
   - `Logistics` / `Loyalty` レンズ、`LOGISTICS_ARTERIES` / `MISSION_VECTORS`、組み込みプリセット＆カスタムピン留め2枠、`Strategic2D` ベース表現、および単一タイル戦術マップ専用 `TacticalLens` を実装。
