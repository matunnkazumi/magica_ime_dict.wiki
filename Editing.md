## 編集方法

### 推奨エディタ
(Visual Studio Code)[https://code.visualstudio.com/]と以下の拡張機能
- (EditorConfig for VS Code)[https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig]
- (YAML)[https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml]

Visual Studio Code以外のエディタの場合は、最低限 (EditorConfig)[https://editorconfig.org/] に対応したものをご利用ください。

### Rubyの準備
[RVM](https://rvm.io/), [rbenv](https://github.com/rbenv/rbenv), [asdv-vm](https://asdf-vm.com/) などのRubyのバージョン切り替えが可能なツールをインストールしてください

```.ruby-version```ファイルから必要なバージョンをインストールして、プロジェクトのルートで```bundle install```を実行してください。

### 項目の編集
[data](https://github.com/matunnkazumi/magica_ime_dict/tree/main/data)ディレクトリ以下のyamlを更新してください。

### ビルド

<dl>
  <dt>辞書ファイル生成</dt>
  <dd><code>bundle exec rake</code></dd>
  <dt>テスト</dt>
  <dd><code>bundle exec rake test</code></dd>
  <dt>静的型解析</dt>
  <dd><code>bundle exec steep check</code></dd>
  <dt>フォーマット</dt>
  <dd><code>bundle exec rubocop</code></dd>
</dl>

### リリース手順
1. [CHANGELOG.md](https://github.com/matunnkazumi/magica_ime_dict/blob/main/CHANGELOG.md) を更新。次バージョンの更新履歴を記述
1. ローカルリポジトリでtagをつける。タグ名はバージョン番号の前に```v```をつける。例: ```v1.0.0```
1. リポジトリにプッシュ。```git push origin <タグ名>```
1. しばらく待つと、[リリース](https://github.com/matunnkazumi/magica_ime_dict/releases)が作成されて辞書ファイルがアップロードされている。

アップロードの自動処理がうまく行っていない場合は、失敗したタグとリリースを一旦消し、[Actions](https://github.com/matunnkazumi/magica_ime_dict/actions)のログから原因を調べて修正し、再びタグ付けから行う。
