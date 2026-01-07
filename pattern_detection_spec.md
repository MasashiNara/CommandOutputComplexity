# Pattern Detection 仕様書

## 1. 概要

### 1.1 目的

Command Output Complexity判定システムにおいて、コマンド出力から構造パターンを検出するためのルールと実装詳細を定義する。

### 1.2 本ドキュメントの位置づけ

「Command Output Complexity 仕様書」の補足ドキュメントとして、以下を詳細化する：
- 各パターンの検出条件
- ヘルパー関数の実装
- 入力データの前提条件
- テストケース

---

## 2. 入力データの前提条件

### 2.1 文字コード

| 項目 | 仕様 |
|------|------|
| 入力文字コード | UTF-8 |
| 非UTF-8入力 | エラーとして処理を中断、またはreplaceモードでデコード |

### 2.2 改行コード

| 項目 | 仕様 |
|------|------|
| 対応改行コード | LF (`\n`)、CRLF (`\r\n`)、CR (`\r`) |
| 内部処理 | すべてLFに正規化してから処理 |

```python
def normalize_newlines(text: str) -> str:
    """改行コードをLFに正規化"""
    return text.replace('\r\n', '\n').replace('\r', '\n')
```

### 2.3 タブ文字

| 項目 | 仕様 |
|------|------|
| タブ文字の扱い | スペース4文字に展開 |
| 理由 | インデントレベル計算の一貫性確保 |

```python
def expand_tabs(text: str, tabsize: int = 4) -> str:
    """タブをスペースに展開"""
    return text.expandtabs(tabsize)
```

### 2.4 前処理パイプライン

```python
def preprocess(raw_output: str) -> str:
    """コマンド出力の前処理"""
    text = normalize_newlines(raw_output)
    text = expand_tabs(text)
    return text
```

---

## 3. パターン定義

### 3.1 パターン一覧

| ID | パターン名 | 説明 | 優先度 |
|----|-----------|------|--------|
| P01 | fixed_width_table | 固定幅カラムのテーブル | 高 |
| P02 | delimited_table | 区切り文字によるテーブル | 高 |
| P03 | key_value | キーバリュー形式 | 中 |
| P04 | hierarchy | インデントによる階層構造 | 中 |
| P05 | sectioned | セクション分割された構造 | 中 |
| P06 | list_items | 箇条書き・リスト形式 | 低 |
| P07 | header_data | ヘッダ行＋データ行の組み合わせ | 高 |
| P08 | repeated_block | 繰り返しブロック構造 | 中 |
| P09 | free_text | 自由形式テキスト（フォールバック） | 最低 |

### 3.2 優先度と複合判定

- 複数パターンに該当する場合、すべてを検出結果として返す
- `detected_patterns`の数は複合パターンの指標となる
- `free_text`は他のパターンが検出されない場合のフォールバック

---

## 4. 各パターンの検出条件

### 4.1 P01: fixed_width_table（固定幅テーブル）

#### 検出条件

1. 3行以上の連続した非空行が存在する
2. 各行で、空白文字の開始位置（カラム位置）が2箇所以上で一致する
3. カラム位置の一致率が80%以上

#### 検出アルゴリズム

```python
def detect_fixed_width_table(lines: list[str]) -> bool:
    """固定幅テーブルを検出"""
    non_empty = [l for l in lines if l.strip()]
    if len(non_empty) < 3:
        return False
    
    # 各行の空白→非空白の遷移位置を取得
    def get_column_positions(line: str) -> set[int]:
        positions = set()
        in_space = True
        for i, char in enumerate(line):
            if in_space and char not in ' \t':
                positions.add(i)
                in_space = False
            elif not in_space and char in ' \t':
                in_space = True
        return positions
    
    # 全行のカラム位置を収集
    all_positions = [get_column_positions(line) for line in non_empty]
    
    # 共通カラム位置を算出
    if not all_positions:
        return False
    
    common_positions = all_positions[0]
    for positions in all_positions[1:]:
        common_positions = common_positions & positions
    
    # 2つ以上の共通カラム位置があり、一致率80%以上
    if len(common_positions) < 2:
        return False
    
    match_rates = []
    for positions in all_positions:
        if positions:
            rate = len(common_positions & positions) / len(positions)
            match_rates.append(rate)
    
    avg_match_rate = sum(match_rates) / len(match_rates) if match_rates else 0
    return avg_match_rate >= 0.8
```

#### 検出例

```
# 検出される（固定幅テーブル）
Port      Status    Speed     Duplex
Gi0/1     Up        1000M     Full
Gi0/2     Down      ---       ---

# 検出されない（カラム位置が不一致）
Name: Router1
IP: 192.168.1.1
Status: Active
```

---

### 4.2 P02: delimited_table（区切り文字テーブル）

#### 検出条件

1. 3行以上の連続した非空行が存在する
2. 特定の区切り文字（`,` `|` `\t`）が各行に同数存在する
3. 区切り文字の出現数が2以上

#### 検出アルゴリズム

```python
def detect_delimited_table(lines: list[str]) -> bool:
    """区切り文字テーブルを検出"""
    DELIMITERS = [',', '|', '\t', ';']
    non_empty = [l for l in lines if l.strip()]
    
    if len(non_empty) < 3:
        return False
    
    for delimiter in DELIMITERS:
        counts = [line.count(delimiter) for line in non_empty]
        
        # 全行で同じ数の区切り文字があり、2つ以上
        if len(set(counts)) == 1 and counts[0] >= 2:
            return True
    
    return False
```

#### 検出例

```
# 検出される（カンマ区切り）
Port,Status,Speed,Duplex
Gi0/1,Up,1000M,Full
Gi0/2,Down,---,---

# 検出される（パイプ区切り）
| Port  | Status | Speed |
| Gi0/1 | Up     | 1000M |
| Gi0/2 | Down   | ---   |
```

---

### 4.3 P03: key_value（キーバリュー形式）

#### 検出条件

1. 「Key: Value」または「Key = Value」形式の行が存在する
2. 該当行が全非空行の40%以上を占める

#### 検出アルゴリズム

```python
import re

def detect_key_value(lines: list[str]) -> bool:
    """キーバリュー形式を検出"""
    # キーバリューのパターン
    KV_PATTERNS = [
        re.compile(r'^[\s]*[\w\s\-\.]+\s*:\s*.+$'),      # Key: Value
        re.compile(r'^[\s]*[\w\s\-\.]+\s*=\s*.+$'),      # Key = Value
        re.compile(r'^[\s]*[\w\s\-\.]+\s*:\s*$'),        # Key: (値なし)
    ]
    
    non_empty = [l for l in lines if l.strip()]
    if not non_empty:
        return False
    
    kv_count = 0
    for line in non_empty:
        for pattern in KV_PATTERNS:
            if pattern.match(line):
                kv_count += 1
                break
    
    return (kv_count / len(non_empty)) >= 0.4
```

#### 検出例

```
# 検出される
Hostname: Router1
IP Address: 192.168.1.1
Status: Active
Uptime: 3 days

# 検出される（混在でも40%以上あれば）
System Information
Hostname: Router1
Model: ISR4331
---
More info below
```

---

### 4.4 P04: hierarchy（階層構造）

#### 検出条件

1. 3種類以上のインデントレベルが存在する
2. インデントの増加が段階的である（1レベルずつ深くなる）

#### 検出アルゴリズム

```python
def detect_hierarchy(lines: list[str]) -> bool:
    """階層構造を検出"""
    non_empty = [l for l in lines if l.strip()]
    if len(non_empty) < 3:
        return False
    
    # 各行のインデント量を取得
    def get_indent(line: str) -> int:
        return len(line) - len(line.lstrip())
    
    indents = [get_indent(line) for line in non_empty]
    unique_indents = sorted(set(indents))
    
    # 3種類以上のインデントレベル
    if len(unique_indents) < 3:
        return False
    
    # 親子関係の確認（インデント増加後に同レベルまたは減少がある）
    has_hierarchy = False
    for i in range(1, len(indents) - 1):
        if indents[i] > indents[i-1] and indents[i+1] <= indents[i]:
            has_hierarchy = True
            break
    
    return has_hierarchy
```

#### 検出例

```
# 検出される
Interface GigabitEthernet0/1
  IP Address: 192.168.1.1
    Subnet Mask: 255.255.255.0
  Status: Up
Interface GigabitEthernet0/2
  IP Address: 192.168.2.1
  Status: Down

# 検出されない（2レベルのみ）
Interface:
  Gi0/1: Up
  Gi0/2: Down
```

---

### 4.5 P05: sectioned（セクション構造）

#### 検出条件

以下のいずれかを満たす：
1. 空行で区切られた2つ以上のブロックが存在し、各ブロックが3行以上
2. 区切り線（`---`, `===`, `***`）が存在する
3. セクションヘッダ（行末が`:`で次行がインデント、または大文字のみの行）が存在する

#### 検出アルゴリズム

```python
def detect_sectioned(lines: list[str]) -> bool:
    """セクション構造を検出"""
    text = '\n'.join(lines)
    
    # パターン1: 区切り線の存在
    separator_patterns = [
        re.compile(r'^-{3,}\s*$', re.MULTILINE),
        re.compile(r'^={3,}\s*$', re.MULTILINE),
        re.compile(r'^\*{3,}\s*$', re.MULTILINE),
    ]
    for pattern in separator_patterns:
        if pattern.search(text):
            return True
    
    # パターン2: セクションヘッダ（行末コロン＋次行インデント）
    for i, line in enumerate(lines[:-1]):
        stripped = line.rstrip()
        if stripped.endswith(':') and not line.startswith(' '):
            next_line = lines[i + 1] if i + 1 < len(lines) else ''
            if next_line.startswith(' ') or next_line.startswith('\t'):
                return True
    
    # パターン3: 大文字のみの行（前後に空行）
    for i, line in enumerate(lines):
        stripped = line.strip()
        if stripped.isupper() and len(stripped) > 3:
            prev_empty = (i == 0) or (not lines[i-1].strip())
            next_empty = (i == len(lines) - 1) or (not lines[i+1].strip())
            if prev_empty or next_empty:
                return True
    
    # パターン4: 空行で区切られた複数ブロック
    blocks = []
    current_block = []
    for line in lines:
        if not line.strip():
            if current_block:
                blocks.append(current_block)
                current_block = []
        else:
            current_block.append(line)
    if current_block:
        blocks.append(current_block)
    
    # 3行以上のブロックが2つ以上
    significant_blocks = [b for b in blocks if len(b) >= 3]
    if len(significant_blocks) >= 2:
        return True
    
    return False
```

#### 検出例

```
# 検出される（区切り線）
Interface Status
---
Gi0/1: Up
Gi0/2: Down

# 検出される（セクションヘッダ）
System Information:
  Hostname: Router1
  Model: ISR4331

Interface Status:
  Gi0/1: Up

# 検出される（大文字ヘッダ）
SYSTEM INFORMATION

Hostname: Router1
Model: ISR4331
```

---

### 4.6 P06: list_items（リスト形式）

#### 検出条件

1. 行頭に箇条書き記号（`-`, `*`, `•`, 数字+`.`）がある行が存在する
2. 該当行が全非空行の30%以上を占める

#### 検出アルゴリズム

```python
def detect_list_items(lines: list[str]) -> bool:
    """リスト形式を検出"""
    LIST_PATTERNS = [
        re.compile(r'^\s*[-*•]\s+'),           # - item, * item, • item
        re.compile(r'^\s*\d+\.\s+'),            # 1. item
        re.compile(r'^\s*\d+\)\s+'),            # 1) item
        re.compile(r'^\s*[a-zA-Z]\.\s+'),       # a. item
        re.compile(r'^\s*[a-zA-Z]\)\s+'),       # a) item
    ]
    
    non_empty = [l for l in lines if l.strip()]
    if not non_empty:
        return False
    
    list_count = 0
    for line in non_empty:
        for pattern in LIST_PATTERNS:
            if pattern.match(line):
                list_count += 1
                break
    
    return (list_count / len(non_empty)) >= 0.3
```

#### 検出例

```
# 検出される
Available commands:
- show interface
- show ip route
- show running-config
- show version

# 検出される（番号付き）
1. Configure interface
2. Set IP address
3. Enable routing
```

---

### 4.7 P07: header_data（ヘッダ＋データ）

#### 検出条件

1. 最初の1-2行がヘッダ行として機能している
2. ヘッダ行の単語数と、データ行の単語数（またはカラム数）が一致する
3. データ行が3行以上存在する

#### 検出アルゴリズム

```python
def detect_header_data(lines: list[str]) -> bool:
    """ヘッダ＋データ形式を検出"""
    non_empty = [l for l in lines if l.strip()]
    if len(non_empty) < 4:  # ヘッダ1行 + データ3行以上
        return False
    
    # 最初の行をヘッダ候補とする
    header = non_empty[0]
    data_lines = non_empty[1:]
    
    # 区切り線をスキップ
    if re.match(r'^[-=]+$', data_lines[0].strip()):
        if len(data_lines) < 4:
            return False
        data_lines = data_lines[1:]
    
    # ヘッダの単語数
    header_words = len(header.split())
    if header_words < 2:
        return False
    
    # データ行の単語数を確認
    matching_count = 0
    for line in data_lines[:10]:  # 最大10行をサンプリング
        data_words = len(line.split())
        # 単語数が一致、または±1の範囲
        if abs(data_words - header_words) <= 1:
            matching_count += 1
    
    return (matching_count / min(len(data_lines), 10)) >= 0.7
```

#### 検出例

```
# 検出される
Port      Status    Speed     Duplex
Gi0/1     Up        1000M     Full
Gi0/2     Down      ---       ---
Gi0/3     Up        100M      Half

# 検出される（区切り線あり）
Interface   IP Address      Status
---------   ----------      ------
Gi0/1       192.168.1.1     Up
Gi0/2       192.168.2.1     Down
```

---

### 4.8 P08: repeated_block（繰り返しブロック）

#### 検出条件

1. 同じ構造のブロックが2回以上繰り返される
2. 各ブロックは2行以上
3. ブロック間は空行または区切り線で分離

#### 検出アルゴリズム

```python
def detect_repeated_block(lines: list[str]) -> bool:
    """繰り返しブロックを検出"""
    # 空行でブロックに分割
    blocks = []
    current_block = []
    for line in lines:
        if not line.strip():
            if current_block:
                blocks.append(current_block)
                current_block = []
        else:
            current_block.append(line)
    if current_block:
        blocks.append(current_block)
    
    # 2行以上のブロックのみを対象
    blocks = [b for b in blocks if len(b) >= 2]
    if len(blocks) < 2:
        return False
    
    # 各ブロックの構造を抽象化
    def abstract_block(block: list[str]) -> tuple:
        result = []
        for line in block:
            # 行を抽象化（値を除去して構造のみ）
            tokens = []
            for word in line.split():
                if re.match(r'^\d+$', word):
                    tokens.append('NUM')
                elif re.match(r'^[\d./:]+$', word):
                    tokens.append('NUMLIKE')
                elif ':' in word and not word.endswith(':'):
                    tokens.append('KV_INLINE')
                elif word.endswith(':'):
                    tokens.append('KEY')
                else:
                    tokens.append('WORD')
            indent = len(line) - len(line.lstrip())
            result.append((indent, tuple(tokens)))
        return tuple(result)
    
    abstractions = [abstract_block(b) for b in blocks]
    
    # 同じ構造が2回以上出現するか
    from collections import Counter
    counts = Counter(abstractions)
    return any(count >= 2 for count in counts.values())
```

#### 検出例

```
# 検出される
Interface: Gi0/1
Status: Up
Speed: 1000M

Interface: Gi0/2
Status: Down
Speed: ---

Interface: Gi0/3
Status: Up
Speed: 100M
```

---

### 4.9 P09: free_text（自由形式テキスト）

#### 検出条件

- 他のパターンがいずれも検出されない場合のフォールバック
- 明示的な検出は行わない

```python
def detect_free_text(lines: list[str], other_patterns_detected: list[str]) -> bool:
    """自由形式テキストを検出（フォールバック）"""
    return len(other_patterns_detected) == 0
```

---

## 5. パターン検出の統合

### 5.1 検出関数

```python
from dataclasses import dataclass
from typing import Callable

@dataclass
class PatternDetector:
    pattern_id: str
    pattern_name: str
    detect_func: Callable[[list[str]], bool]
    priority: int  # 数値が小さいほど優先

DETECTORS = [
    PatternDetector('P01', 'fixed_width_table', detect_fixed_width_table, 1),
    PatternDetector('P02', 'delimited_table', detect_delimited_table, 1),
    PatternDetector('P07', 'header_data', detect_header_data, 1),
    PatternDetector('P03', 'key_value', detect_key_value, 2),
    PatternDetector('P04', 'hierarchy', detect_hierarchy, 2),
    PatternDetector('P05', 'sectioned', detect_sectioned, 2),
    PatternDetector('P08', 'repeated_block', detect_repeated_block, 2),
    PatternDetector('P06', 'list_items', detect_list_items, 3),
]

def detect_patterns(output: str) -> list[str]:
    """コマンド出力から全パターンを検出"""
    preprocessed = preprocess(output)
    lines = preprocessed.split('\n')
    
    detected = []
    for detector in DETECTORS:
        try:
            if detector.detect_func(lines):
                detected.append(detector.pattern_name)
        except Exception as e:
            # エラー時はスキップしてログ出力
            print(f"Warning: {detector.pattern_name} detection failed: {e}")
    
    # フォールバック
    if not detected:
        detected.append('free_text')
    
    return detected
```

### 5.2 検出パターン数の算出

```python
def count_detected_patterns(output: str) -> int:
    """検出されたパターン数を返す"""
    patterns = detect_patterns(output)
    # free_textはカウントしない
    return len([p for p in patterns if p != 'free_text'])
```

---

## 6. ヘルパー関数の実装

### 6.1 _count_indent_levels

```python
def count_indent_levels(lines: list[str]) -> int:
    """インデントレベルの種類数を返す"""
    non_empty = [l for l in lines if l.strip()]
    if not non_empty:
        return 0
    
    indents = set()
    for line in non_empty:
        indent = len(line) - len(line.lstrip())
        indents.add(indent)
    
    return len(indents)
```

### 6.2 _count_blank_line_groups

```python
def count_blank_line_groups(lines: list[str]) -> int:
    """空行グループの数を返す（セクション区切りの数）"""
    in_blank = False
    blank_groups = 0
    
    for line in lines:
        if not line.strip():
            if not in_blank:
                in_blank = True
        else:
            if in_blank:
                blank_groups += 1
                in_blank = False
    
    return blank_groups
```

### 6.3 _has_section_headers

```python
def has_section_headers(output: str) -> bool:
    """セクションヘッダの存在を確認"""
    lines = output.split('\n')
    
    # パターン1: 区切り線
    for line in lines:
        stripped = line.strip()
        if re.match(r'^[-=*]{3,}$', stripped):
            return True
    
    # パターン2: 行末コロン＋次行インデント
    for i, line in enumerate(lines[:-1]):
        stripped = line.rstrip()
        if stripped.endswith(':') and stripped[:-1].strip() and not line.startswith(' '):
            next_line = lines[i + 1]
            if next_line.startswith(' ') or next_line.startswith('\t'):
                return True
    
    # パターン3: 大文字のみの行
    for i, line in enumerate(lines):
        stripped = line.strip()
        if stripped and stripped.isupper() and len(stripped) > 3 and ' ' in stripped:
            return True
    
    # パターン4: [Section] 形式
    for line in lines:
        if re.match(r'^\[[\w\s]+\]\s*$', line.strip()):
            return True
    
    return False
```

### 6.4 _calculate_structure_variance

```python
def calculate_structure_variance(lines: list[str]) -> float:
    """行構造のバラつきを計算（0.0〜1.0）"""
    non_empty = [l for l in lines if l.strip()]
    if len(non_empty) <= 1:
        return 0.0
    
    def abstract_line(line: str) -> str:
        tokens = []
        
        # インデント
        if line != line.lstrip():
            tokens.append('INDENT')
        
        # 各単語を抽象化
        for word in line.split():
            if re.match(r'^\d+$', word):
                tokens.append('NUM')
            elif re.match(r'^[\d./:]+$', word):
                tokens.append('NUMLIKE')
            elif ':' in word:
                tokens.append('KV')
            elif re.match(r'^[A-Z]+$', word):
                tokens.append('UPPER')
            else:
                tokens.append('WORD')
        
        return ' '.join(tokens)
    
    abstractions = [abstract_line(l) for l in non_empty]
    unique_patterns = set(abstractions)
    
    return len(unique_patterns) / len(abstractions)
```

### 6.5 _calc_diff_ratio（複数出力用）

```python
def calc_diff_ratio(outputs: list[str]) -> float:
    """複数出力間の構造差分率を計算"""
    if len(outputs) < 2:
        return 0.0
    
    def get_structure(output: str) -> list[str]:
        lines = [l for l in output.split('\n') if l.strip()]
        return [abstract_line(l) for l in lines]
    
    structures = [get_structure(out) for out in outputs]
    
    # 最初の出力を基準に差分を計算
    base = structures[0]
    total_diff = 0
    total_lines = 0
    
    for struct in structures[1:]:
        # 行数の差
        max_len = max(len(base), len(struct))
        min_len = min(len(base), len(struct))
        
        # 共通部分の比較
        diff_count = max_len - min_len  # 行数差
        for i in range(min_len):
            if base[i] != struct[i]:
                diff_count += 1
        
        total_diff += diff_count
        total_lines += max_len
    
    return total_diff / total_lines if total_lines > 0 else 0.0
```

---

## 7. テストケース

### 7.1 パターン検出テストケース

```python
TEST_CASES_PATTERN = [
    # P01: fixed_width_table
    {
        "id": "P01_001",
        "input": """Port      Status    Speed     Duplex
Gi0/1     Up        1000M     Full
Gi0/2     Down      ---       ---
Gi0/3     Up        100M      Half""",
        "expected_patterns": ["fixed_width_table", "header_data"],
    },
    
    # P02: delimited_table
    {
        "id": "P02_001",
        "input": """Port,Status,Speed,Duplex
Gi0/1,Up,1000M,Full
Gi0/2,Down,---,---
Gi0/3,Up,100M,Half""",
        "expected_patterns": ["delimited_table", "header_data"],
    },
    
    # P03: key_value
    {
        "id": "P03_001",
        "input": """Hostname: Router1
IP Address: 192.168.1.1
Status: Active
Uptime: 3 days, 2:15:30""",
        "expected_patterns": ["key_value"],
    },
    
    # P04: hierarchy
    {
        "id": "P04_001",
        "input": """Interface GigabitEthernet0/1
  Description: Uplink
  IP Address:
    Primary: 192.168.1.1/24
    Secondary: 192.168.1.2/24
  Status: Up
Interface GigabitEthernet0/2
  Description: Downlink
  Status: Down""",
        "expected_patterns": ["hierarchy", "repeated_block"],
    },
    
    # P05: sectioned
    {
        "id": "P05_001",
        "input": """System Information:
  Hostname: Router1
  Model: ISR4331

Interface Status:
  Gi0/1: Up
  Gi0/2: Down

Routing Summary:
  Total Routes: 150
  Active: 148""",
        "expected_patterns": ["sectioned", "key_value"],
    },
    
    # P06: list_items
    {
        "id": "P06_001",
        "input": """Available commands:
- show interface
- show ip route
- show running-config
- show version
- show arp""",
        "expected_patterns": ["list_items"],
    },
    
    # P08: repeated_block
    {
        "id": "P08_001",
        "input": """Interface: Gi0/1
Status: Up
Speed: 1000M

Interface: Gi0/2
Status: Down
Speed: ---

Interface: Gi0/3
Status: Up
Speed: 100M""",
        "expected_patterns": ["repeated_block", "key_value"],
    },
    
    # P09: free_text
    {
        "id": "P09_001",
        "input": """This is a simple message.
No specific structure here.
Just plain text output.""",
        "expected_patterns": ["free_text"],
    },
]
```

### 7.2 複雑度判定テストケース

```python
TEST_CASES_COMPLEXITY = [
    # TRIVIAL
    {
        "id": "COMPLEXITY_001",
        "input": """Hostname: Router1
Uptime: 3 days""",
        "expected_complexity": "TRIVIAL",
        "expected_patterns": ["key_value"],
    },
    
    # SIMPLE
    {
        "id": "COMPLEXITY_002",
        "input": """Port      Status    Speed
Gi0/1     Up        1000M
Gi0/2     Down      ---
Gi0/3     Up        100M
Gi0/4     Up        1000M""",
        "expected_complexity": "SIMPLE",
    },
    
    # MODERATE
    {
        "id": "COMPLEXITY_003",
        "input": """System: Router1
Model: ISR4331

Port      Status    Speed
Gi0/1     Up        1000M
Gi0/2     Down      ---""",
        "expected_complexity": "MODERATE",
    },
    
    # COMPLEX
    {
        "id": "COMPLEXITY_004",
        "input": """System Information:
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
  0.0.0.0/0       192.168.1.254   Gi0/1""",
        "expected_complexity": "COMPLEX",
    },
]
```

### 7.3 複数出力テストケース

```python
TEST_CASES_MULTI_OUTPUT = [
    # STABLE
    {
        "id": "MULTI_001",
        "outputs": [
            """Port    Status
Gi0/1   Up
Gi0/2   Up""",
            """Port    Status
Gi0/1   Down
Gi0/2   Up""",
        ],
        "expected_variation_type": "STABLE",
        "expected_overall_complexity": "SIMPLE",
    },
    
    # ADDITIVE
    {
        "id": "MULTI_002",
        "outputs": [
            """Port    Status   Speed
Gi0/1   Up       1000M
Gi0/2   Down     ---""",
            """Port    Status   Speed
Gi0/1   Up       1000M
  Errors: 0
  Packets: 12345
Gi0/2   Down     ---
  Errors: 0
  Packets: 0""",
        ],
        "expected_variation_type": "ADDITIVE",
        "expected_overall_complexity": "MODERATE",
    },
    
    # SECTIONAL
    {
        "id": "MULTI_003",
        "outputs": [
            """Interface Status
---
Gi0/1: Up
Gi0/2: Down""",
            """Interface Status
---
Gi0/1: Up
Gi0/2: Down

Traffic Statistics
---
Interface   RxPackets   TxPackets
Gi0/1       123456      654321
Gi0/2       0           0""",
        ],
        "expected_variation_type": "SECTIONAL",
        "expected_overall_complexity": "COMPLEX",
    },
    
    # VARIABLE
    {
        "id": "MULTI_004",
        "outputs": [
            """Total Interfaces: 4
Active: 2
Inactive: 2""",
            """Interface Detail Report
=======================
Port      Status    Speed     Duplex
Gi0/1     Up        1000M     Full
Gi0/2     Down      ---       ---
Gi0/3     Up        100M      Half
Gi0/4     Down      ---       ---""",
        ],
        "expected_variation_type": "VARIABLE",
        "expected_overall_complexity": "MODERATE",
    },
]
```

---

## 8. 実装上の注意事項

### 8.1 パフォーマンス

- 大きな出力（1000行以上）の場合、サンプリングを検討する
- 正規表現はコンパイル済みオブジェクトを再利用する

### 8.2 エラーハンドリング

- 各パターン検出は独立してtry-catchで囲む
- 1つのパターン検出が失敗しても、他の検出を継続する

### 8.3 ログ出力

- 検出されたパターンと、その判定理由をログ出力できるようにする
- デバッグモードでは、各判定の中間結果も出力する

### 8.4 拡張性

- 新しいパターンの追加は、`PatternDetector`の追加のみで対応可能
- ベンダー固有のパターンは、別ファイルで定義して動的にロードする設計を推奨

---

## 9. 改訂履歴

| バージョン | 日付 | 変更内容 |
|-----------|------|----------|
| 1.0 | 2025-01-07 | 初版作成 |
