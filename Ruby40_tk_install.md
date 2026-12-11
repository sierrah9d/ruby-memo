# Ruby 4.0.10 + Ruby/Tk インストールガイド（Windows）

作成日：2026年11月4日
更新日：2026年12月11日

Tk は、ウィンドウ、ボタン、文字入力欄などの GUI（グラフィカルユーザーインターフェース）を作るためのツールキットです。Tcl というプログラミング言語と組み合わせて開発されており、Ruby から Tk を使うためのライブラリを Ruby/Tk といいます。Ruby/Tk は `tk` という名前の gem として配布されています。
ここでは Windows に Ruby+Devkit 4.0.10-1（x64）をインストールし、 `tk` gem を導入して、ウィンドウを表示するまでの手順を説明します。

※ このガイドは Intel / AMD の64ビット Windows 向けです。

> **注：gem とは**  
> gem は、Ruby のライブラリやツールを配布するためのパッケージです。gem のインストール・更新・削除を管理する仕組みが **RubyGems** で、`gem` コマンドで操作します。RubyInstaller には RubyGems も含まれるため、別途導入する必要はありません。

<!--
Ruby 3.2 向けの旧ガイドで扱った `gem install tk` のビルド失敗は、今回の環境では解消しています。GCC 12 系への固定や、GCC の更新を抑止する設定は行いません。`tk` gem は、通常の `gem install tk` でインストールします。
-->

## 1. インストーラーをダウンロードする

[RubyInstaller for Windows のダウンロードページ](https://rubyinstaller.org/downloads/)を開き、**WITH DEVKIT** の **Ruby+Devkit 4.0.10-1 (x64)** をダウンロードしてください。これは2026年12月11日時点の掲載版です。以降は、セキュリティ修正を含む Ruby 4.0 系の最新安定版を選び、本文のバージョン番号を読み替えてください。別系列に変更する場合は、Ruby/Tk の対応状況も確認してください。

![RubyInstaller のダウンロードページ。WITH DEVKIT の Ruby+Devkit 4.0.10-1 (x64) を選択](<image/fig01.png>)

## 2. Ruby をインストールする

ダウンロードしたインストーラーを起動します。

### インストール対象を選ぶ

通常は **Install for me only (recommended)** を選びます。

![インストール対象の選択画面](<image/fig02.png>)

### ライセンスを確認する

内容を確認し、同意する場合は **I accept the License** を選択して **Next** をクリックします。

![ライセンスへの同意画面](<image/fig03.png>)

### インストール先とオプションを指定する

インストール先の例は `C:\Ruby40-x64` です。`D:\Ruby40-x64` など、別のドライブでも構いません。空白や日本語を含まないパスを指定してください。必要容量はインストーラーの表示を確認し、MSYS2 の追加パッケージや更新時のダウンロード領域も考慮して、数 GB 程度の空きを確保しておくと安心です。

- **Add Ruby executables to your PATH**：チェックします。
- **Associate .rb and .rbw files with this Ruby installation**：この Ruby にファイルを関連付ける場合にチェックします。

Ruby 3.2 などが既にある場合は、**別のフォルダ**にインストールしてください。RubyInstaller の[公式案内](https://rubyinstaller.org/downloads/)でも、異なる系列の Ruby は別フォルダへの導入が案内されています。

![インストール先と PATH・ファイル関連付けの設定](<image/fig04.png>)

### MSYS2 を含めてインストールする

コンポーネント選択では、**MSYS2 development toolchain** にチェックを入れます。これは `tk` gem のネイティブ拡張をビルドするために使います。

![MSYS2 development toolchain を選択したコンポーネント画面](<image/fig05.png>)

### 完了後に ridk install を実行する

完了画面で **Run 'ridk install' to set up MSYS2 and development toolchain.** にチェックを入れたまま **Finish** をクリックします。

![ridk install の実行を選択した完了画面](<image/fig06.png>)

## 3. MSYS2 と開発ツールをセットアップする

> **注：MSYS2 と MINGW について**  
> **MSYS2** は、Windows 上でソフトウェアをビルドするための開発環境です。Unix 系のコマンドや、開発ツール・ライブラリを導入・更新するパッケージ管理ツール `pacman` を提供します。  
> **MinGW（MINGW）** は、Windows で動くプログラムを C/C++ などから作るための開発ツール群です。ここでは、その流れをくむ **mingw-w64** の GCC コンパイラなどを使い、`tk` gem に含まれる C 言語の拡張部分をビルドします。本ガイドの Ruby（`x64-mingw-ucrt`）では、64ビット Windows の UCRT に対応した開発環境を使います。  
> 参考：[MSYS2 の概要](https://www.msys2.org/docs/what-is-msys2/)、[MSYS2 の開発環境](https://www.msys2.org/docs/environments/)

続いて表示される画面には、次の選択肢があります。

```text
1 - MSYS2 base installation
2 - MSYS2 system update (optional)
3 - MSYS2 and MINGW development toolchain
```

入力欄が画像のように `[1,3]` となっていれば、**何も入力せず Enter** を押し、デフォルトの 1 と 3 を実行します。次に選択画面で `2` を入力して Enter を押し、開発環境を更新します。更新中に MSYS2 の終了・再起動を求められた場合は案内に従い、改めて `ridk install` の `2` を実行して残りの更新を完了してください。MSYS2 は一部のパッケージだけでなく、環境全体を更新する方式です（[公式の更新手順](https://www.msys2.org/docs/updating/)）。処理完了後、選択画面の既定値が `[]` になっていれば、何も入力せず Enter を押して終了します。

![ridk install の初期選択画面。既定値は 1,3](<image/fig07.png>)

完了画面でチェックを外してしまった場合は、次の手順4で説明する Ruby startmenu の **Install MSYS2-Devkit** を選ぶか、そこから開いたコマンドプロンプトで次を実行すれば同じセットアップを開始できます。

```bat
ridk install
```

## 4. Ruby 4.0.10 が使われているか確認する

Windows のスタートメニューから **Ruby 4.0** を選びます。この項目には **Ruby startmenu を起動するコマンド**が登録されています。

Ruby startmenu が開いたら、左下の **C:> / ruby enabled command line** を選択します。

![Ruby startmenu。左下の ruby enabled command line を選択](<image/fig08.png>)

以降のコマンドは、ここから開いたコマンドプロンプト（cmd.exe）で実行してください。

```bat
where ruby
ruby -v
where gem
where ridk
```

`ruby -v` が `ruby 4.0.10`、プラットフォームが `x64-mingw-ucrt` になっていることを確認します。`where` で複数の候補が表示された場合は、先頭が今回導入した Ruby の `bin` フォルダになっていることも確認してください。

以前の Ruby が優先される場合は、まず今回インストールした Ruby の startmenu からコマンドプロンプトを開き直してください。古い Ruby は既存のプログラムで必要な場合があるため、削除する必要はありません。現在のコマンドプロンプトだけで PATH の優先順位を変更する場合は、次を実行します。`C:\Ruby40-x64` は実際のインストール先に合わせてください。

```bat
set "PATH=C:\Ruby40-x64\bin;%PATH%"
ruby -v
```

この設定は現在のコマンドプロンプトを閉じると無効になります。通常のコマンドプロンプトでも恒久的に使うには、次のように設定します。

1. Windows のスタートメニューで「環境変数」を検索し、「システム環境変数の編集」→「環境変数」を開きます。
2. 「ユーザー環境変数」の `Path` を選択して「編集」を押し、`C:\Ruby40-x64\bin` を追加します。既にあれば重複して追加せず、古い Ruby の項目より上に移動します。他のアプリの項目は残してください。
3. 「システム環境変数」の `Path` にも古い Ruby が登録されている場合は、そちらが優先されることがあります。変更には管理者権限が必要なため、共有環境への影響を確認して該当項目を整理するか、Ruby startmenu を使い続けてください。
4. 各画面を「OK」で閉じ、コマンドプロンプトを新しく開きます。Windows Terminal やエディター内の端末を使う場合は、そのアプリ自体も起動し直し、`where ruby`、`ruby -v`、`where gem`、`where ridk` を再確認します。

<!---
### 補足：Ruby のバージョン管理と RVM

[RVM（Ruby Version Manager）](https://rvm.io/)は、複数バージョンの Ruby のインストール・切り替え・削除を管理するツールです。プロジェクトごとに使う Ruby を指定したり、gemset という仕組みで gem の組み合わせを分けたりできます。Ruby を更新する際も、新しいバージョンを追加して切り替えることで、以前の環境を残して動作確認できます。なお、名称は「RMV」ではなく **RVM** です。

ただし、RVM は主に Linux や macOS などの Unix 系環境で使うツールです。[公式の導入案内](https://rvm.io/rvm/install)では Windows 上の Cygwin や WSL（Windows Subsystem for Linux）にも言及していますが、本ガイドの **RubyInstaller で導入した Windows 版 Ruby を、cmd.exe から管理するためのツールではありません**。WSL 上で RVM を使う場合は Linux 側に別の Ruby 環境を構築することになり、Tcl/Tk の導入方法も本ガイドとは異なります。この手順を進めるために RVM を導入する必要はありません。
--->

RubyInstaller で複数の Ruby を別フォルダに導入した場合は、各バージョンの Ruby startmenu を使うほか、付属の `ridk use` で使用する Ruby を切り替えられます。

```bat
ridk use
ruby -v
where ruby
where gem
```

`ridk use` を実行し、表示された候補から使いたい Ruby を選びます。切り替え後は、上記のコマンドでバージョンとパスを確認してください。これは現在のコマンドプロンプトで使う Ruby の切り替えであり、Windows の PATH の恒久設定や、Ruby 本体の新規インストール・更新を行うものではありません。新しい Ruby は RubyInstaller で導入します。また、別系列の Ruby に切り替えた場合は、その Ruby の環境で `gem install tk` を実行してください。

参考：[RubyInstaller の ridk コマンド](https://github.com/oneclick/rubyinstaller2/wiki/The-ridk-tool)

## 5. tk gem をインストールする

まず RubyGems のバージョンを確認します。`gem -v` が表示するのは、`tk` gem ではなく、パッケージ管理ツール RubyGems 自体のバージョンです。最新の公開版は [RubyGems の rubygems-update ページ](https://rubygems.org/gems/rubygems-update)で確認できます。2026年12月11日時点では **4.1.2** です。更新が必要な場合は `gem update --system` を実行し、再度バージョンを確認してください。

```bat
gem -v
gem update --system
gem -v
```

次に以下のコマンドで `tk` gem をインストールします。

```bat
gem install tk
```

ビルドには少し時間がかかることがあります。エラーなく終了し、`Successfully installed tk-...` と表示されればインストール成功です。

2026年12月11日時点の [RubyGems の公開情報](https://rubygems.org/gems/tk)では、最新版は **0.6.0** です。インストールされたバージョンを確認するには以下のコマンドを実行します。

```bat
gem list --local tk
```

## 6. ウィンドウを表示して動作確認する

まず、次のコマンドで簡単なウィンドウを表示します。**cmd.exe にそのまま貼り付けられる引用符**にしています。

```bat
ruby -e "require 'tk'; TkRoot.new { title 'Tk OK' }; TkLabel.new { text 'Ruby/Tk OK' }.pack; Tk.after(5000) { exit }; Tk.mainloop"
```

`Tk OK` というタイトルのウィンドウに `Ruby/Tk OK` と表示され、約5秒後に閉じれば、基本的な動作確認は完了です。

![Tk OK window](<image/fig09.png>)

ファイルで確認する場合は、以下のプログラムを文字コード UTF-8 でファイル名を `tk_test.rb` として保存します。

```ruby
require 'tk'

root = TkRoot.new do
  title 'Ruby 4.0 + Tk'
end

TkLabel.new(root) do
  text 'Ruby/Tk が動きました！'
  padx 24
  pady 16
  pack
end

TkButton.new(root) do
  text '閉じる'
  command proc { root.destroy }
  pack
end

Tk.mainloop
```

保存したフォルダに移動して以下を実行してください。

```bat
ruby tk_test.rb
```

日本語のラベルと「閉じる」ボタンが表示され、ボタンを押して終了できることを確認します。新しく端末を開いて実行する際も、手順4と同様に Ruby startmenu の **ruby enabled command line** からコマンドプロンプトを開いてください。

## 7. うまく動かない場合

### 別の Ruby が使われている／tk が見つからない

```bat
where ruby
ruby -v
gem env home
gem list --local tk
```

Ruby 4.0.10 が選ばれていることと、その Ruby に `tk` がインストールされていることを確認してください。

### ネイティブ拡張のビルドに失敗する

`Failed to build gem native extension` はビルドが失敗したことを示しています。その直前のエラーと、表示された `mkmf.log` や `gem_make.out` の保存先を確認してください。

- `make` や C コンパイラが見つからない場合は、`ridk install` の `3` が正常に完了しているか確認します。
- Tcl/Tk のヘッダーやライブラリが見つからない場合は、使用中の Ruby が `x64-mingw-ucrt` であることを確認し、同じ Ruby のコマンドプロンプトで次を実行します。

```bat
ridk exec pacman -Syu
ridk exec pacman -S --needed mingw-w64-ucrt-x86_64-tk
gem install tk
```

最初の更新で MSYS2 の終了を求められた場合は、コマンドプロンプトを開き直し、`ridk exec pacman -Syu` を再実行して更新を完了してから次へ進んでください。`pacman -Sy` だけを実行してから個別パッケージを入れる手順は、部分更新になるため避けます。

### インストールできたが DLL の読み込みに失敗する

`require 'tk'` の際に `LoadError` や DLL の読み込みエラーが出る場合は、Ruby startmenu から開いたコマンドプロンプトで次を試します。

```bat
ridk enable
ruby tk_test.rb
```

`ridk enable` は、そのコマンドプロンプトで MSYS2 のツールや DLL を利用するための環境変数を設定します。それでも失敗する場合は、`ridk version` の出力とエラーメッセージを確認してください。別の Ruby や別アーキテクチャ向けにビルドされた gem をコピーせず、使用する Ruby で `gem install tk` を実行します。

参考：[ridk の公式説明](https://github.com/oneclick/rubyinstaller2/wiki/The-ridk-tool)、[Ruby/Tk のソースと導入案内](https://github.com/ruby/tk)
