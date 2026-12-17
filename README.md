# UltraGrid 全行を子行を含めてループする方法

UltraGrid の全行を、子行 (子バンドの行) も含めてループするサンプルです。
親子関係のあるデータでは、行の `ChildBands` を再帰的にたどる必要があります。
このサンプルでは、再帰呼び出しを行う `TraverseAllRowsHelper` メソッドで、通常の行とグループ化行の件数を数え、ボタンのクリックでメッセージボックスに表示します。

詳しい解説は、KB 記事「[UltraGrid 全行を子行を含めてループする方法](https://kb.jp.infragistics.com/?p=4939)」を参照してください。

## ポイント

- [Form1.cs](KB4939-SampleApp/Form1.cs): `GetData` が都道府県 (親) と人 (子) の 2 つの `DataTable` を `DataRelation` で結んだ `DataSet` を作ります。`TraverseAllRowsHelper` が各行の `ChildBands` を再帰的にたどり、`button1_Click` がその結果を表示します。

## 実行方法

Visual Studio でソリューション `KB4939-SampleApp.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 です。
Infragistics Windows Forms v20.2 のアセンブリ (`Infragistics4.*.v20.2`) への参照が必要です。サンプルには含まれていないため、該当する版の製品をインストールするか、参照を設定し直してください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
