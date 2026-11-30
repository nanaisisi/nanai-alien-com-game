# 軽量シミュレーションモード検討書：回避案・副実装 (Fallback Lite Simulation Mode)

> [!IMPORTANT]
> **本書の位置づけ（回避案・非メイン実装）**:
> 本ドキュメントは、[`./PERFORMANCE_OPTIMIZATION_ARCHITECTURE.md`](./PERFORMANCE_OPTIMIZATION_ARCHITECTURE.md)（プランA：純粋最適化）をメイン実装として進めたうえで、**それでも終盤パフォーマンスが許容値を超えた場合（または低スペック環境向け救済オプションが必要になった場合）にのみ発動する「プランB（回避案・副実装）」**の設計控えです。
> **標準開発ラインでは実装しません。** 将来の差し替え時に「ここまで細かく考えた仕様の結果・手触り」を損なわないための粗視化（Simulation LOD）設計ガイドとして保持します。

※リポジトリ内ドキュメント規則に従い、本ファイル内のリンクはすべてリポジトリ内相対パスで記載されています。

---

## 1. 設計原則：「結果・手触り」を残す粗視化（Simulation LOD）

終盤負荷を下げるためにシステムを単純に削除してしまうと、本作の魅力である戦略的トレードオフが失われます。また、標準モードと全く異なる別ルールを作ると二重保守になり破綻します。

そのためプランBでは、**「細かいシミュレーションが生み出す『戦略上の傾向・結果』を、軽量な近似式と集計モデルで再現する（粗視化）」**ことを原則とします。

### 1.1 部分降格（Per-Domain Fallback）の原則

ゲーム全体を一括で軽量モードへ落とすのではなく、プロファイラ（`TurnStageTimings`）で**実測上ボトルネックと判明した1ドメインだけ**を副実装へ差し替える運用を第一選択とします。

---

## 2. ドメイン別の粗視化・結果近似設計（Full vs Lite 比較）

各ドメインで「何を省略し、どの結果・手触りを残すか」の対応表です。

| 対象ドメイン | Full（標準：精密モデル） | Lite（副実装：近似モデル） | 維持される戦略体験・手触り | 参照仕様書 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 兵站・弾薬C規格** | タイル間グラフの品目別フロー＋口径/代替品ごとの在庫探索 | **連結補給圏バケツ近似**: 連結された補給網を1プール化し、インフラ結合度と規格共通化率の係数式で補給効率を算出 | 「共通化率を上げると整備が楽」「インフラ切断で枯渇」の判断軸を維持 | [`../units/force/COMBAT_GROUP_LOGISTICS_INTEGRATION.md`](../units/force/COMBAT_GROUP_LOGISTICS_INTEGRATION.md) |
| **2. 戦闘団TO&E・共食い** | サブユニット/モジュール単位の損耗・残骸回収・共食い遷移 | **兵科比率＋係数近似**: 兵科比率（戦車/IFV/砲/航空）と稼働率・現地改修係数から数式で損耗・共食い劣化を算出 | 「重機甲は強いが整備が重い」「現地改修の非互換ペナルティ」を維持 | [`../units/force/COMBAT_GROUP_LOGISTICS_INTEGRATION.md`](../units/force/COMBAT_GROUP_LOGISTICS_INTEGRATION.md) |
| **3. 土地利用・サブタイル** | 親タイル内のサブタイル個別配置・自律開発評価 | **親タイル集計モデル**: 4大カテゴリ比率＋Tier 0〜4＋隣接6タイルシナジーのみで計算（サブタイル個別管理を省略） | 脱都市開発・集積経済・公害とエイリアン刺激の構図を維持 | [`../specs/LAND_USE_SYSTEM.md`](../specs/LAND_USE_SYSTEM.md) |
| **4. 5段階索敵（FoW）** | 標高・遮蔽・電子戦の厳密LOSレイキャスト | **距離＋遮蔽係数テーブル**: 整数距離の視界/レーダー半径＋タイル遮蔽係数で5段階判定（レイキャスト省略） | 5段階探知表現（暗黒〜完全走査）と偵察アセットの差別化を維持 | [`../specs/FOG_OF_WAR_AND_RECON_SYSTEM.md`](../specs/FOG_OF_WAR_AND_RECON_SYSTEM.md) |
| **5. エイリアン生態・NPC** | 毎ターン全巣窟・全タイル瘴気拡散＋NPC詳細計画 | **Nターン間引き＋戦域統計**: 瘴気拡散・巣窟評価を2〜3ターン毎へバッチ間引きし、非接触戦線は統計的押し引きで近似 | スウォーム発生・兵站絞首の脅威と展開のドラマ性を維持 | [`../specs/ALIEN_ECOLOGY_AND_NEST_SYSTEM.md`](../specs/ALIEN_ECOLOGY_AND_NEST_SYSTEM.md) |
| **6. ログ・履歴保持** | 直近Nターン詳細＋マイルストーン圧縮 | **サマリー＋異常アラートのみ**: 正常稼働ログの記録を停止し、警告・介入要請のみ記録 | ステアリングUIでの異常検知能力を維持 | [`./AUTOMATION_EXECUTION_ARCHITECTURE.md`](./AUTOMATION_EXECUTION_ARCHITECTURE.md) |

---

## 3. 空間LODハイブリッド運用案（距離・関心ベース）

全体を一律に `Lite` 化する前に、**「プレイヤーの関心領域だけ `Full`、遠方だけ `Lite`」**とする空間LOD方式も副実装の選択肢として定義します。

- **`Full` 維持対象**:
  - プレイヤーが手動介入中（Level 1〜3）の方面軍・戦域
  - プレイヤー部隊と敵・エイリアンが接触・交戦中の周辺エリア
- **`Lite` 降格対象**:
  - プレイヤーの視界外にある遠方のAI国家間戦線
  - 脅威が存在しない完全後方の安全地帯（内政・兵站の集計処理）

---

## 4. 差し替えアーキテクチャとセーブデータ互換ルール

プランA（[`./PERFORMANCE_OPTIMIZATION_ARCHITECTURE.md`](./PERFORMANCE_OPTIMIZATION_ARCHITECTURE.md)）で規定した**「計算過程と正規結果データの分離」**が守られていれば、副実装は以下のようにクリーンに差し替え可能です。

### 4.1 システム切り替え構造案（Rust）

```rust
use bevy::prelude::*;

/// ドメイン単位で計算精度（Full / Lite）を切り替える設定リソース
/// ※標準開発ラインではすべて Full 固定とし、Lite システム自体は未登録とする
#[derive(Resource, Debug, Clone, Reflect)]
pub struct SimulationFidelity {
    pub logistics_lite: bool,
    pub ecology_lite: bool,
    pub recon_lite: bool,
    pub land_use_lite: bool,
}

impl Default for SimulationFidelity {
    fn default() -> Self {
        Self {
            logistics_lite: false,
            ecology_lite: false,
            recon_lite: false,
            land_use_lite: false,
        }
    }
}

pub fn is_logistics_full(fidelity: Res<SimulationFidelity>) -> bool {
    !fidelity.logistics_lite
}

pub fn is_logistics_lite(fidelity: Res<SimulationFidelity>) -> bool {
    fidelity.logistics_lite
}
```

### 4.2 セーブデータ互換ルール

- `Full` と `Lite` は**同じ正規結果コンポーネント（例：`TileSupplyState`, `CombatGroupReadiness`）を出力契約として共有**する。
- セーブデータには「親タイル集計値・軍団サマリー・勢力資源」の正規データのみを永続化し、経路キャッシュや展開済みサブタイル等の派生データは保存しない（または破棄可能にする）。
- これにより、プレイ途中の終盤から特定のドメインだけ `Lite` へ切り替えてもセーブデータの整合性が保たれる。

---

## 5. 発動判断基準（着工トリガー）

本ドキュメントの内容を実際にコード実装してよいのは、以下の条件をすべて満たした場合のみとします。

1. [`./PERFORMANCE_OPTIMIZATION_ARCHITECTURE.md`](./PERFORMANCE_OPTIMIZATION_ARCHITECTURE.md) のプランA施策（遅延実体化、Dirty差分更新、グラフ縮約、ステージ内並列化、描画バッチング）を実施済みであること。
2. 終盤テスト盤面での `TurnStageTimings` 実測において、特定ステージが目標上限（ターン解決 3.0秒超過等）を継続的に上回り、アルゴリズム最適化の余地が乏しいと判断されたこと。
3. 上記を満たした場合でも、まず該当1ドメインのみに限定して副実装を導入すること。
