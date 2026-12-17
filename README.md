# XamDataGrid の Field にコードビハインドでバインドする方法

XamDataGrid の `Field` を、コードビハインドで ViewModel のプロパティにバインドするサンプルです。

詳しい解説は、KB 記事「[XamDataGrid の Field にコードビハインドでバインドする方法](https://kb.jp.infragistics.com/?p=9261)」を参照してください。

`Window.Loaded` で `Field` を生成し、`BindingOperations.SetBinding` で `Field.AllowEditProperty` に ViewModel の `IsAllowEdit` をバインドして、ID 列を編集不可にしています。`DataSource` も同じ方法でバインドしています。

## ポイント

- [MainWindow.xaml.cs](XamDataGrid-sample/MainWindow.xaml.cs): `Window_Loaded` で `FieldLayout` と `Field` を生成し、`AllowEdit` と `DataSource` をバインドしています。
- [MainWindowViewModel.cs](XamDataGrid-sample/MainWindowViewModel.cs): 編集可否を制御する `IsAllowEdit` (初期値 `false`) と、データの `Items` を持ちます。
- [MainWindow.xaml](XamDataGrid-sample/MainWindow.xaml): XamDataGrid の定義だけを置いています。

## 実行方法

Visual Studio でソリューション `XamDataGrid-sample.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 で、InfragisticsWPF4.DataPresenter.v21.2.dll、InfragisticsWPF4.Editors.v21.2.dll、InfragisticsWPF4.v21.2.dll を参照しています。参照先の DLL は含まれていないため、Infragistics Ultimate UI for WPF をインストールしたうえで、参照を解決してください。
元の zip には、プロジェクトのフォルダーがもう 1 つ (`XamDataGrid-sample/XamDataGrid-sample`) 入れ子で入っていました。こちらは、最初のセルを選択するだけの別のコードで、記事の説明とは異なります。記事の説明に対応するのは `XamDataGrid-sample/MainWindow.xaml.cs` 側です。
作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
