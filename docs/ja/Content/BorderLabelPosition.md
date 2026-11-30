<div id="border-label-position"></div>

# 境界線ラベルの位置

`BorderLabelPosition` は、[Sandboxie Plus の境界線](BorderColor.md)に表示するサンドボックス名ラベルの辺と位置を制御します。バージョン 1.19.1 以降で利用できるサンドボックスごとの設定です。`BorderColor` でラベルを有効にする必要があります。

<div id="syntax"></div>

## 構文

`BorderLabelPosition=placement,percent[,text_mode[,movement_mode]]`

| フィールド | 値 |
| --- | --- |
| `placement` | `top`、`bottom`、`left`、`right`。 |
| `percent` | `0` から `100` までの整数。ラベルサイズとフレームの余白を差し引いた、移動可能な範囲で測定します。上下の辺では左から右、左右の辺では上から下に進みます。 |
| `text_mode` | `stacked`、`stacked-compact`、`rotated`、`mirrored`。省略時は `stacked` です。 |
| `movement_mode` | `fixed`、`adaptive`、`adaptive-opposite`、`adaptive-any`。省略時は `adaptive-any` です。 |

値がない場合や無効な場合は、`top,50,stacked,adaptive-any` を使用します。`bottom,50` など、従来の 2 フィールドの値も有効です。

<div id="usage"></div>

## 使用例

```ini
[DefaultBox]
BorderLabelPosition=left,50,rotated,adaptive-any
```

左辺の中央に、上から下へ読むラベルを配置します。選択した位置ではクリップされる場合、適応モードが別の辺を選ぶことがあります。英語 UI では、**Sandbox Options > General Options > Box Border** の **Sandbox label** 領域にこれらのコントロールがあります。

> [!NOTE]
> 旧版の SandMan では、境界線コントロールは **General Options > Box Options > Appearance** にあります。位置のコントロールが見つからない場合、そのビルドではまだ対応していない可能性があります。現在の配置については、[境界線の色](BorderColor.md#sandman-interface)を参照してください。

<div id="side-label-text"></div>

## 左右の辺のラベルテキスト

上下の辺ではテキストを横書きで表示します。テキストモードは左右の辺に適用されます。

| モード | 動作 |
| --- | --- |
| `stacked` | 正立した文字を縦に並べます。 |
| `stacked-compact` | 正立した文字を、追加の行間なしで縦に並べ、上下に 1 ピクセルの余白を設けます。フォントサイズは変わりません。 |
| `rotated` | 上から下へ読みます。英語 UI では **Rotated down** と表示されます。 |
| `mirrored` | 下から上へ読みます。英語 UI では **Rotated up** と表示されます。 |

積み重ねモードでは、フォントが対応している場合に縦書き用の括弧を使用します。テキストが収まらない場合は、フォントを縮小せずにクリップします。

<div id="movement-when-clipped"></div>

## クリップされる場合の移動

| モード | 動作 |
| --- | --- |
| `fixed` | ラベルを自動的に移動しません。 |
| `adaptive` | 選択した辺で、クリップされるラベルを内側へ移動します。 |
| `adaptive-opposite` | 最初に反対側の辺を試し、そこでもクリップされる場合は、選択した辺の内側へ移動します。 |
| `adaptive-any` | 選択した辺、反対側の辺、残りの辺の順に試し、収まらない場合は内側へ移動します。選択した辺に再び収まるようになると、その辺に戻ります。 |

残りの辺のうちラベルが収まる辺では、`adaptive-any` はモニターの境界までの余裕が大きい辺を選びます。同じ余裕の場合は一定の順序で選びます。`BorderExcludeTaskbar` が適用される場合はモニターの作業領域を、それ以外の場合はモニター全体の境界を使用します。既存の最前面ウィンドウの例外は引き続き適用されます。ウィンドウが完全に画面外にある場合や、表示できる領域が足りない場合、ラベル全体を表示できないことがあります。

`BorderColor` のラベルモード `in` と `out` は、選択した辺を基準に適用されます。`BorderInsideMaximized` は独立した設定で、移動モードが `fixed` でも、最大化またはスナップされたウィンドウの外側の境界線とラベルを内側へ移動できます。フォントの選択については、[境界線ラベルのフォント](BorderLabelFont.md)を参照してください。
