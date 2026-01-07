# Command Output Complexity 仕様書

## 1. 概要

### 1.1 目的

ネットワーク機器のCLIコマンド出力の複雑度を自動判定し、TextFSMテンプレート生成時に適切なプロンプトを選択するための分類システム。

### 1.2 背景

LLMによるTextFSMテンプレート自動生成において、シンプルなコマンド出力に対して過剰な情報（複雑なパターンの対応例など）を含むプロンプトを使用すると、生成精度が低下する問題が確認された。コマンド出力の複雑度に応じてプロンプトを使い分けることで、生成精度の向上を図る。

### 1.3 適用範囲

- ネットワーク機器のCLI情報表示系コマンドの出力
- テキストベースの構造化データ出力

### 1.4 関連ドキュメント

| ドキュメント名 | 説明 |
|---------------|------|
| Pattern Detection 仕様書 | パターン検出ロジックの詳細定義、ヘルパー関数実装、テストケース |

---

## 2. 複雑度レベル定義

| レベル | 名称 | 説明 | 典型的な特徴 |
|--------|------|------|--------------|
| Level 1 | TRIVIAL | 極めて単純な出力 | 1〜5行、単一パターン、抽出項目が少数 |
| Level 2 | SIMPLE | 単純な出力 | 単一パターンの繰り返し構造、行構造の一貫性が高い |
| Level 3 | MODERATE | 中程度の複雑さ | 複数パターンだが構造は明確、セクション分割なし |
| Level 4 | COMPLEX | 複雑な出力 | 複合パターン、セクション分割あり、構造の多様性が高い |

---

## 3. 測定指標（Metrics）

### 3.1 指標一覧

| 指標名 | 型 | 説明 |
|--------|-----|------|
| line_count | int | 空行を除いた有効行数 |
| indent_levels | int | 出現するインデントレベルの種類数 |
| detected_patterns | int | 検出された構造パターンの種類数 |
| blank_line_groups | int | 空行による論理的セクション分割の数 |
| has_section_headers | bool | セクションヘッダの有無 |
| structure_variance | float | 行構造のバラつき度（0.0〜1.0） |

### 3.2 各指標の詳細

#### 3.2.1 line_count

```
定義: 空行および空白のみの行を除いた行数
計算: len([l for l in lines if l.strip()])
```

#### 3.2.2 indent_levels

```
定義: 行頭のインデント量（スペース数）のユニーク数
計算: len(set(len(l) - len(l.lstrip()) for l in non_empty_lines))
備考: インデント量0も1レベルとしてカウント
```

#### 3.2.3 detected_patterns

```
定義: 検出された構造パターンの種類数
対象パターン:
  - fixed_width_table: 固定幅カラムのテーブル
  - delimited_table: 区切り文字によるテーブル
  - key_value: キーバリュー形式（"Key: Value" または "Key = Value"）
  - hierarchy: インデントによる階層構造
  - sectioned: セクション分割された構造
  - list: 箇条書き・リスト形式
  - free_text: 自由形式テキスト
  - header_data: ヘッダ行＋データ行の組み合わせ
  - summary_detail: サマリ＋詳細の構成
  - repeated_block: 繰り返しブロック構造
```

#### 3.2.4 blank_line_groups

```
定義: 連続する空行（1行以上）で区切られたセクションの数 - 1
計算: 空行グループの出現回数
例:
  "AAA\nBBB\n\nCCC\nDDD" → 1（2セクションに分割 = 1つの区切り）
  "AAA\nBBB\nCCC" → 0（分割なし）
```

#### 3.2.5 has_section_headers

```
定義: 明示的なセクションヘッダの存在有無
検出条件（いずれかに該当）:
  - 行末がコロン「:」で終わり、次行がインデントされている
  - 「---」「===」「***」などの区切り線の存在
  - 大文字のみの行で、前後に空行がある
  - 「[SectionName]」形式のヘッダ
```

#### 3.2.6 structure_variance

```
定義: 行構造パターンのバラつきを示す指標（0.0〜1.0）
計算: ユニークな行構造パターン数 / 全有効行数
解釈:
  - 0.0〜0.2: 高い一貫性（ほぼ同じ構造の繰り返し）
  - 0.2〜0.5: 中程度の一貫性
  - 0.5〜1.0: 低い一貫性（行ごとに構造が異なる）
```

**行構造の抽象化ルール:**

| 元のトークン | 抽象化後 |
|-------------|---------|
| 数字のみ（例: 123） | NUM |
| 数字とドット（例: 192.168.1.1） | NUMLIKE |
| コロンを含む（例: Key:） | KV |
| その他の文字列 | WORD |
| 行頭インデントあり | INDENT（接頭辞として付与） |

---

## 4. 判定ロジック

### 4.1 判定フロー

```
START
  │
  ├─ line_count <= 5 AND detected_patterns == 1
  │     → TRIVIAL
  │
  ├─ detected_patterns == 1 AND structure_variance < 0.2
  │     → SIMPLE
  │
  ├─ detected_patterns <= 2 AND has_section_headers == false
  │     → MODERATE
  │
  └─ それ以外
        → COMPLEX
```

### 4.2 判定条件詳細

#### Level 1: TRIVIAL

```
条件（すべて満たす）:
  - line_count <= 5
  - detected_patterns == 1
```

#### Level 2: SIMPLE

```
条件（すべて満たす）:
  - TRIVIAL条件を満たさない
  - detected_patterns == 1
  - structure_variance < 0.2
```

#### Level 3: MODERATE

```
条件（すべて満たす）:
  - TRIVIAL, SIMPLE条件を満たさない
  - detected_patterns <= 2
  - has_section_headers == false
```

#### Level 4: COMPLEX

```
条件:
  - 上記いずれの条件も満たさない
```

### 4.3 補助的判定指標（オプション）

以下の指標は、境界ケースの判定精度向上に使用可能。

| 指標 | SIMPLE寄り | COMPLEX寄り |
|------|-----------|-------------|
| 区切り文字の種類数 | 1種類 | 2種類以上 |
| 最長行と最短行の文字数差 | 小さい（< 30） | 大きい（>= 30） |
| 数値トークンの出現率 | 高い（> 0.3） | 低い or 極端に混在 |
| コロン「:」を含む行の割合 | 0% or 100% | 中間値（10%〜90%） |

---

## 5. 複数出力の扱い

### 5.1 概要

同一コマンドでも装置の状態（設定のenable/disable等）により出力内容が変化する場合がある。このような場合、複数のコマンド出力サンプルを入力としてTextFSMテンプレートを生成する必要がある。

本セクションでは、複数出力を入力とする場合の複雑度判定方法を定義する。

### 5.2 基本方針

```
個別複雑度 + 出力間の変動タイプ → 総合複雑度
```

単純な結合や最大値のみの判定は避け、変動の性質を考慮した判定を行う。

### 5.3 変動タイプ定義

| 変動タイプ | 名称 | 説明 | 典型例 |
|-----------|------|------|--------|
| STABLE | 安定 | 構造同一、値のみ変動 | ポート数は同じ、Status値のみ異なる |
| ADDITIVE | 追加型 | 条件により行/項目が追加 | enable時に追加項目が出現 |
| SECTIONAL | セクション追加型 | 条件によりセクションが追加 | enable時にサブセクション丸ごと追加 |
| VARIABLE | 可変型 | 構造自体が大きく変化 | モードにより出力形式が根本的に異なる |

### 5.4 変動タイプ検出ロジック

#### 5.4.1 検出フロー

```
START
  │
  ├─ 全出力の抽象化行構造が完全一致
  │     → STABLE
  │
  ├─ 検出パターン種類が全出力で同一
  │     │
  │     ├─ 行数差 <= 5
  │     │     → ADDITIVE
  │     │
  │     └─ 行数差 > 5
  │           → SECTIONAL
  │
  └─ それ以外
        → VARIABLE
```

#### 5.4.2 検出に使用する指標

| 指標 | 説明 |
|------|------|
| abstract_lines | 各出力の行を抽象化したリスト |
| pattern_union | 全出力で検出されたパターンの和集合 |
| pattern_intersection | 全出力で検出されたパターンの積集合 |
| line_variance | 最大行数 - 最小行数 |

### 5.5 総合複雑度決定マトリクス

個別出力の最大複雑度と変動タイプから総合複雑度を決定する。

```
                    │ STABLE  │ ADDITIVE │ SECTIONAL │ VARIABLE │
────────────────────┼─────────┼──────────┼───────────┼──────────┤
max = TRIVIAL       │ TRIVIAL │ SIMPLE   │ SIMPLE    │ MODERATE │
max = SIMPLE        │ SIMPLE  │ SIMPLE   │ MODERATE  │ MODERATE │
max = MODERATE      │ MODERATE│ MODERATE │ COMPLEX   │ COMPLEX  │
max = COMPLEX       │ COMPLEX │ COMPLEX  │ COMPLEX   │ COMPLEX  │
```

**判定ルール:**

1. STABLE: 最大複雑度をそのまま使用
2. ADDITIVE: 最大複雑度から1段階上げる（上限MODERATE）
3. SECTIONAL: 最大複雑度から1段階上げる
4. VARIABLE: 最大複雑度から2段階上げる

### 5.6 複数出力分析の出力仕様

```json
{
  "individual_analyses": [
    {
      "output_index": 0,
      "complexity_level": "SIMPLE",
      "metrics": { ... }
    },
    {
      "output_index": 1,
      "complexity_level": "MODERATE",
      "metrics": { ... }
    }
  ],
  "variation_type": "ADDITIVE",
  "max_complexity": "MODERATE",
  "overall_complexity": "MODERATE",
  "structural_diff_ratio": 0.25,
  "common_structure": {
    "detected_patterns": ["fixed_width_table"],
    "stable_line_ranges": [[0, 0], [1, 2]]
  },
  "variable_parts": [
    {
      "description": "インデントされた詳細情報行",
      "appears_in_outputs": [1],
      "line_pattern": "INDENT KV"
    }
  ]
}
```

### 5.7 LLMへの情報伝達

複数出力の場合、総合複雑度に加えて変動パターンの情報をLLMに伝達することで生成精度を向上させる。

#### 5.7.1 伝達すべき情報

| 情報 | 必須 | 説明 |
|------|------|------|
| overall_complexity | ○ | 総合複雑度（プロンプト選択に使用） |
| variation_type | ○ | 変動タイプ |
| common_structure | ○ | 全出力に共通する構造 |
| variable_parts | ○ | 出力間で変動する部分の説明 |
| sample_count | △ | 入力サンプル数 |

#### 5.7.2 プロンプトテンプレート例

```
## 出力の特徴
- 基本構造: {common_structure.detected_patterns}
- 変動タイプ: {variation_type}
- サンプル数: {sample_count}

## 共通部分
{common_structure_description}

## 変動部分
{variable_parts_description}

## 注意事項
以下の複数サンプルを参考に、すべてのパターンに対応する
TextFSMテンプレートを生成してください。
変動部分はオプショナルな値として扱い、出現しない場合も
正しくパースできるようにしてください。

---
### サンプル1（基本）
{output_1}

### サンプル2（{variation_description}）
{output_2}
```

### 5.8 複数出力の判定例

#### 5.8.1 STABLE の例

**出力1:**
```
Port    Status   Speed
Gi0/1   Up       1000M
Gi0/2   Up       100M
```

**出力2:**
```
Port    Status   Speed
Gi0/1   Down     ---
Gi0/2   Up       1000M
```

- 個別複雑度: [SIMPLE, SIMPLE]
- 変動タイプ: STABLE（構造同一、値のみ変動）
- 総合複雑度: SIMPLE

#### 5.8.2 ADDITIVE の例

**出力1（基本）:**
```
Port    Status   Speed
Gi0/1   Up       1000M
Gi0/2   Down     ---
```

**出力2（詳細表示enable）:**
```
Port    Status   Speed
Gi0/1   Up       1000M
  Errors: 0
  Packets: 12345
Gi0/2   Down     ---
  Errors: 0
  Packets: 0
```

- 個別複雑度: [SIMPLE, MODERATE]
- 変動タイプ: ADDITIVE（インデント行が追加）
- 総合複雑度: MODERATE

#### 5.8.3 SECTIONAL の例

**出力1（基本）:**
```
Interface Status
---
Gi0/1: Up
Gi0/2: Down
```

**出力2（統計表示enable）:**
```
Interface Status
---
Gi0/1: Up
Gi0/2: Down

Traffic Statistics
---
Interface   RxPackets   TxPackets
Gi0/1       123456      654321
Gi0/2       0           0
```

- 個別複雑度: [SIMPLE, MODERATE]
- 変動タイプ: SECTIONAL（セクション丸ごと追加）
- 総合複雑度: COMPLEX

#### 5.8.4 VARIABLE の例

**出力1（サマリモード）:**
```
Total Interfaces: 4
Active: 2
Inactive: 2
```

**出力2（詳細モード）:**
```
Interface Detail Report
=======================
Port      Status    Speed     Duplex    MTU
Gi0/1     Up        1000M     Full      1500
Gi0/2     Down      ---       ---       1500
Gi0/3     Up        100M      Half      1500
Gi0/4     Down      ---       ---       1500
```

- 個別複雑度: [TRIVIAL, SIMPLE]
- 変動タイプ: VARIABLE（構造が根本的に異なる）
- 総合複雑度: MODERATE

### 5.9 避けるべき方法

| 方法 | 問題点 |
|------|--------|
| 単純結合 | 出力間の境界が不明確になり、構造検出が誤動作する |
| 最大値のみ | 変動の性質が失われ、LLMへの情報が不足する |
| 平均値 | 複雑度レベルは順序尺度であり、平均に意味がない |
| 最小値 | 最も単純なケースしか考慮されず、対応漏れが発生する |

### 5.10 実装上の注意

1. **出力順序の保持**: 入力された複数出力の順序を保持し、どの出力がどの条件に対応するか追跡可能にする

2. **共通構造の抽出精度**: 行単位の比較だけでなく、トークン単位での共通部分抽出を検討する

3. **変動部分の説明生成**: variable_partsの説明は、可能であれば自動生成し、LLMへの指示に含める

4. **サンプル数の上限**: 入力サンプルが多すぎる場合（目安: 5以上）、代表的なサンプルを選択するロジックを検討する

---

## 6. 出力仕様

### 5.1 Metrics出力

```json
{
  "line_count": 15,
  "indent_levels": 2,
  "detected_patterns": 1,
  "blank_line_groups": 0,
  "has_section_headers": false,
  "structure_variance": 0.13
}
```

### 5.2 判定結果出力

```json
{
  "complexity_level": "SIMPLE",
  "metrics": { ... },
  "detected_pattern_types": ["fixed_width_table"],
  "recommended_prompt": "simple_prompt.txt"
}
```

---

## 7. プロンプト選択マッピング

| 複雑度レベル | プロンプトファイル | プロンプト内容 |
|-------------|-------------------|---------------|
| TRIVIAL | minimal_prompt.txt | TextFSM基本説明のみ、例なし |
| SIMPLE | simple_prompt.txt | 該当パターン1種の例のみ |
| MODERATE | moderate_prompt.txt | 該当パターン複数の例 |
| COMPLEX | full_prompt.txt | 全パターン対応例＋複合パターン説明 |

---

## 8. 実装例

### 7.1 Python実装（参考）

```python
from enum import Enum
from dataclasses import dataclass
import re


class OutputComplexity(Enum):
    TRIVIAL = "trivial"
    SIMPLE = "simple"
    MODERATE = "moderate"
    COMPLEX = "complex"


@dataclass
class ComplexityMetrics:
    line_count: int
    indent_levels: int
    detected_patterns: int
    blank_line_groups: int
    has_section_headers: bool
    structure_variance: float


def calculate_metrics(output: str) -> ComplexityMetrics:
    """コマンド出力のメトリクスを計算する"""
    lines = output.split('\n')
    non_empty_lines = [l for l in lines if l.strip()]
    
    return ComplexityMetrics(
        line_count=len(non_empty_lines),
        indent_levels=_count_indent_levels(non_empty_lines),
        detected_patterns=_count_detected_patterns(output),
        blank_line_groups=_count_blank_line_groups(lines),
        has_section_headers=_has_section_headers(output),
        structure_variance=_calculate_structure_variance(non_empty_lines),
    )


def classify_complexity(output: str) -> OutputComplexity:
    """コマンド出力の複雑度を判定する"""
    m = calculate_metrics(output)
    
    if m.line_count <= 5 and m.detected_patterns == 1:
        return OutputComplexity.TRIVIAL
    
    if m.detected_patterns == 1 and m.structure_variance < 0.2:
        return OutputComplexity.SIMPLE
    
    if m.detected_patterns <= 2 and not m.has_section_headers:
        return OutputComplexity.MODERATE
    
    return OutputComplexity.COMPLEX


# --- 複数出力分析の実装 ---

class VariationType(Enum):
    STABLE = "stable"
    ADDITIVE = "additive"
    SECTIONAL = "sectional"
    VARIABLE = "variable"


@dataclass
class MultiOutputAnalysis:
    individual_complexities: list[OutputComplexity]
    variation_type: VariationType
    max_complexity: OutputComplexity
    overall_complexity: OutputComplexity
    structural_diff_ratio: float
    common_structure: dict
    variable_parts: list[dict]


def analyze_multi_outputs(outputs: list[str]) -> MultiOutputAnalysis:
    """複数のコマンド出力を分析する"""
    # 1. 各出力の複雑度を算出
    complexities = [classify_complexity(out) for out in outputs]
    max_complexity = max(complexities, key=lambda x: list(OutputComplexity).index(x))
    
    # 2. 出力間の変動タイプを判定
    variation_type = _detect_variation_type(outputs)
    
    # 3. 総合複雑度を決定
    overall = _determine_overall_complexity(max_complexity, variation_type)
    
    # 4. 共通構造と変動部分を抽出
    common, variable = _extract_structure_diff(outputs)
    
    return MultiOutputAnalysis(
        individual_complexities=complexities,
        variation_type=variation_type,
        max_complexity=max_complexity,
        overall_complexity=overall,
        structural_diff_ratio=_calc_diff_ratio(outputs),
        common_structure=common,
        variable_parts=variable,
    )


def _detect_variation_type(outputs: list[str]) -> VariationType:
    """出力間の変動タイプを検出する"""
    structures = [_abstract_structure(out) for out in outputs]
    
    # 全出力の抽象化行構造が完全一致 → STABLE
    if all(s['abstract_lines'] == structures[0]['abstract_lines'] for s in structures):
        return VariationType.STABLE
    
    # パターン種類を比較
    pattern_sets = [set(s['patterns']) for s in structures]
    pattern_union = set.union(*pattern_sets)
    pattern_intersection = set.intersection(*pattern_sets)
    
    if pattern_union == pattern_intersection:
        # パターン種類は同じだが構造が異なる
        line_counts = [s['line_count'] for s in structures]
        line_variance = max(line_counts) - min(line_counts)
        
        if line_variance <= 5:
            return VariationType.ADDITIVE
        else:
            return VariationType.SECTIONAL
    
    return VariationType.VARIABLE


def _determine_overall_complexity(
    max_complexity: OutputComplexity,
    variation_type: VariationType
) -> OutputComplexity:
    """総合複雑度を決定する"""
    complexity_order = list(OutputComplexity)
    current_index = complexity_order.index(max_complexity)
    
    promotion = {
        VariationType.STABLE: 0,
        VariationType.ADDITIVE: 1,
        VariationType.SECTIONAL: 1,
        VariationType.VARIABLE: 2,
    }
    
    new_index = min(current_index + promotion[variation_type], len(complexity_order) - 1)
    
    # ADDITIVEの場合は上限MODERATE
    if variation_type == VariationType.ADDITIVE:
        moderate_index = complexity_order.index(OutputComplexity.MODERATE)
        new_index = min(new_index, moderate_index)
    
    return complexity_order[new_index]


def _abstract_structure(output: str) -> dict:
    """出力の構造を抽象化する"""
    lines = output.strip().split('\n')
    non_empty = [l for l in lines if l.strip()]
    
    abstract_lines = []
    for line in non_empty:
        tokens = []
        if line != line.lstrip():
            tokens.append("INDENT")
        for word in line.split():
            if re.match(r'^\d+$', word):
                tokens.append("NUM")
            elif re.match(r'^[\d./:]+$', word):
                tokens.append("NUMLIKE")
            elif ':' in word:
                tokens.append("KV")
            else:
                tokens.append("WORD")
        abstract_lines.append(" ".join(tokens))
    
    return {
        'abstract_lines': abstract_lines,
        'line_count': len(non_empty),
        'patterns': _detect_patterns(output),  # 別途実装
    }


def _extract_structure_diff(outputs: list[str]) -> tuple[dict, list[dict]]:
    """共通構造と変動部分を抽出する"""
    # 簡易実装: 最初の出力を基準に差分を検出
    structures = [_abstract_structure(out) for out in outputs]
    base = structures[0]['abstract_lines']
    
    common_lines = []
    for i, line in enumerate(base):
        if all(
            i < len(s['abstract_lines']) and s['abstract_lines'][i] == line
            for s in structures
        ):
            common_lines.append(i)
    
    common = {
        'stable_line_indices': common_lines,
        'detected_patterns': list(set.intersection(*[set(s['patterns']) for s in structures])),
    }
    
    variable = []
    for idx, s in enumerate(structures[1:], 1):
        diff_lines = [
            i for i, line in enumerate(s['abstract_lines'])
            if i >= len(base) or base[i] != line
        ]
        if diff_lines:
            variable.append({
                'output_index': idx,
                'diff_line_indices': diff_lines,
                'description': f"出力{idx}で異なる行: {diff_lines}",
            })
    
    return common, variable
```

---

## 9. 判定例

### 8.1 TRIVIAL の例

```
Hostname: Router1
Uptime: 3 days, 2:15:30
```

- line_count: 2
- detected_patterns: 1（key_value）
- 判定: TRIVIAL

### 8.2 SIMPLE の例

```
Port      Status    Speed     Duplex
Gi0/1     Up        1000M     Full
Gi0/2     Up        100M      Full
Gi0/3     Down      ---       ---
Gi0/4     Up        1000M     Full
```

- line_count: 5
- detected_patterns: 1（fixed_width_table）
- structure_variance: 0.1
- 判定: SIMPLE

### 8.3 MODERATE の例

```
Interface: GigabitEthernet0/1
Status: Up
Speed: 1000Mbps

Interface: GigabitEthernet0/2
Status: Down
Speed: ---
```

- detected_patterns: 2（key_value, repeated_block）
- has_section_headers: false
- 判定: MODERATE

### 8.4 COMPLEX の例

```
System Information:
  Hostname: Router1
  Model: ISR4331
  
Interface Summary:
-------------------------------------------
Port      Status    Speed     Duplex
Gi0/1     Up        1000M     Full
Gi0/2     Down      ---       ---

Routing Table:
  Destination     Gateway         Interface
  10.0.0.0/8      192.168.1.1     Gi0/1
  0.0.0.0/0       192.168.1.254   Gi0/1
```

- detected_patterns: 3以上
- has_section_headers: true
- blank_line_groups: 2
- 判定: COMPLEX

---

## 10. 改訂履歴

| バージョン | 日付 | 変更内容 |
|-----------|------|----------|
| 1.0 | 2025-01-07 | 初版作成 |
| 1.1 | 2025-01-07 | 複数出力の扱い（セクション5）を追加 |
| 1.2 | 2025-01-07 | 関連ドキュメント（Pattern Detection仕様書）への参照を追加 |

---

## 11. 今後の拡張予定

1. 機械学習による判定精度向上（十分なデータ蓄積後）
2. ネットワーク機器ベンダー固有パターンへの対応
3. 判定結果のフィードバックループ実装
