<div id="border-label-font"></div>

# 境界線ラベルのフォント

`BorderLabelFont` は、[Sandboxie Plus の境界線](BorderColor.md)に表示するサンドボックス名ラベルのフォントを選択します。バージョン 1.19.1 以降で利用できるサンドボックスごとの設定です。値がない場合や空の場合は、**Segoe UI Bold** と既存の `BorderColor` のラベルサイズ参照値を使用します。

<div id="syntax"></div>

## 構文

`BorderLabelFont=family[,weight][,italic][,underline][,strikeout][,style=name][,face=name][,native=family][,pt=points][,script=id]`

| フィールド | 意味 |
| --- | --- |
| `family` | フォントファミリー。省略すると Segoe UI を使用します。 |
| `weight` | `thin`、`extralight`、`light`、`regular`、`medium`、`demibold`、`bold`、`extrabold`、`black`。既定は bold です。その他のネイティブウェイトは `weight=1` から `weight=1000` で指定します。 |
| `italic`、`underline`、`strikeout` | オプションの斜体、下線、取り消し線。 |
| `style`、`face` | ネイティブスタイル名と完全なフォントフェイス名。名前付きスタイルは、指定したネイティブのアウトラインフォントフェイスに解決される必要があります。 |
| `native` | Qt のファミリー名と異なる場合の、ネイティブ GDI ファミリー名。 |
| `pt` | `1` から `512` までの明示的なポイントサイズ。省略すると、従来の `BorderColor` のラベルサイズ参照値を使用します。 |
| `script` | セレクターが記憶する、0 以上の文字体系フィルター ID。`0` は Any を意味します。ラベルの言語、方向、レンダラーの文字セットは変更しません。 |

<div id="usage"></div>

## 使用例

```ini
[DefaultBox]
BorderLabelFont=Arial,bold,pt=12
```

ラベルを表示するには、`BorderColor` でラベルを有効にする必要があります。英語 UI では、**Sandbox Options > General Options > Box Border** の **Sandbox label** 領域にフォントとラベルサイズのコントロールがあります。フォント選択画面で対応するネイティブフォントをプレビューできます。Reset ボタンはフォントの上書き設定を消去し、従来のサイズ指定に戻します。

> [!NOTE]
> 旧版の SandMan では、これらのコントロールは **General Options > Box Options > Appearance** にあります。現在の配置と他の境界線コントロールについては、[境界線の色](BorderColor.md#sandman-interface)を参照してください。

たとえば、SandMan で保存した選択内容は次のようになります。

```ini
BorderLabelFont=Arial,bold,style=Bold,face=Arial Bold,pt=12.50,script=1
```

名前付きフェイスのウェイトと斜体はネイティブスタイルのメタデータによって決まります。下線と取り消し線は別の効果です。保存したフェイスが存在しない場合や使用できない場合、SandMan は診断メッセージを出力して Segoe UI Bold にフォールバックします。

<div id="font-names-and-compatibility"></div>

## フォント名と互換性

通常の空白、Unicode、安全な句読点は、そのまま読みやすい形で記述できます。キー付きの名前フィールドでは、パーセント記号、カンマ、制御文字、先頭と末尾の空白を UTF-8 のパーセントエスケープで記述します。ファミリー名のエスケープが必要な場合は、最初のフィールドを空にして `family` キーを使用します。

```ini
BorderLabelFont=,bold,family=Example%2C Font
```

`family` キーは最初のフィールドより優先されます。従来のファミリー名と書式のみの値も有効です。未知の旧形式のスタイルトークンは無視され、最後のウェイトトークンが優先されます。認識されるキー付きフィールドが重複している場合や形式が不正な場合、その値は無効です。

ラベルの配置については、[境界線ラベルの位置](BorderLabelPosition.md)を参照してください。
