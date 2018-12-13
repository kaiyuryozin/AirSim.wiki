# Build AirSim on Linux
現在推奨され、テストされている環境は、Ubuntu 16.04 LTSです。 理論的には、他のディストリビューションやOSXでも構築できますが、テストしていません。
## Install and Build
### Epic Gamesに登録されていることを確認してください。 
これは、Unreal Engineのソースコードにアクセスするために必要です。  
お気に入りのフォルダでUnrealをクローンしてビルドしてください。  
（これには時間がかかることがあります）。 注：現在、Unreal 4.18のみをサポートしています。  

### GitHubプロジェクトをクローンするフォルダに移動する
```
git clone -b 4.18 https://github.com/EpicGames/UnrealEngine.git
cd UnrealEngine
./Setup.sh
./GenerateProjectFiles.sh
```
### AirSimをクローンしてビルドする：
GitHubプロジェクトをクローンするフォルダに移動する  
```
git clone https://github.com/Microsoft/AirSim.git
cd AirSim
./setup.sh
./build.sh
```
## Build Unreal Environment
Unreal環境の構築  
最後に、あなたの車の環境をホストするUnrealプロジェクトが必要になります。  
AirSimには、使用できる「ブロック環境」が組み込まれています。  
または、独自に作成することもできます。   
Unreal Environmentの設定を参照してください。

## How to Use AirSim
AirSimの使い方  
上記の手順に従ってAirSimを設定すると、  
* UnrealEngineフォルダに移動し、UnrealEngine/Engine/Binaries/Linux/UE4Editorを実行してUnrealを起動します。
* Unreal Engineからプロジェクトを開くか作成するかどうかを確認するメッセージが表示されたら、Browseを選択してAirSim/Unreal/Environments/Blocks（または独自のUnrealプロジェクト）を選択します。
* プロジェクトの変換を促すプロンプトが表示された場合は、[その他のオプション]または[インプレース変換]オプションを探します。
* ビルドのプロンプトが表示されたら、[はい]を選択します。 AirSimプラグインを無効にするように求められたら、いいえを選択します。
* Unreal Editorが読み込まれたら、Playボタンを押します。 

ヒント：[検索]ボックスの[編集]  -  [エディタの設定]で、[CPU]と入力し、[バックグラウンドでCPUを使用する]チェックボックスをオフにします。
使用可能なさまざまなオプションについては、APIとsettings.jsonの使用を参照してください。  

## FAQ
よくある質問

「コンパイルできませんでした。ソースから手動で再構築してみてください。  
これは、コンパイルエラーまたはgchファイルが古くなっているために発生する可能性があります。  
あなたのコンソールウィンドウを見てください。

あなたは以下のようなものを見ますか？
```
fatal errorfatal error: : file  
'/usr/include/linux/version.h''/usr/include/linux/version.h'  has  been  modified  since  the  precompiled  header
```
この場合、そのメッセージの後に続く* .gchファイルを探して削除して、もう一度やり直してください。  
ここでは、Unreal Engineのフォーラムに関連するスレッドがあります。  

コンソールに他のコンパイルエラーが表示された場合は、それらのソースファイルを開いて、変更が原因であるかどうか確認してください。  
そうでない場合は、GitHubの問題として報告してください。  

* Unrealがクラッシュしました！何が問題になったのかをどうやって知るのですか
MyUnrealProject / Saved / Crashesフォルダーに移動し、そのサブディレクトリー内のMyProject.logファイルを検索します。このファイルの最後にスタックトレースとメッセージが表示されます。また、Diagnostics.txtファイルを参照することもできます。

* LinuxでIDEを使用するには？
Qt CreatorまたはCodeLiteを使用することができます。 Qt Creatorの使用方法はこちらから入手できます。

* WindowsマシンからLinux用にコンパイルすることはできますか？
はい、できますが、テストしていません。ここで指示を見つけることができます。

* AirSimはどのコンパイラとstdlibを使用しますか？
Unreal Engineと同じコンパイラ、Clang 5.0、stdlib、libc ++を使用しています。 AirSimのsetup.shは自動的に両方をダウンロードします。 libc ++のソースコードは、llvm-source-（version）フォルダに複製され、lcv-libc ++を使用するllvm-buildフォルダに組み込まれています。

* AirSimでどのようなバージョンのCMakeを使用していますか？
3.9.0以上。これはUbuntu 16.04のデフォルトではないので、setup.shはそれをインストールします。 cmake --versionを使ってCMakeのバージョンを確認することができます。古いバージョンをお使いの場合は、以下の手順に従ってください。またはCMakeのWebサイトを参照してください。

* BashOnWindowsでAirSimをコンパイルできますか？
はい。ただし、BashOnWindowsからUnrealを実行することはできません。したがって、これはLinuxのコンパイルをチェックするのには有益ですが、エンドツーエンドの実行はチェックしないでください。 BashOnWindowsインストールガイドを参照してください。以前のバージョンにはさまざまな問題があったため、最新バージョン（Windows 10 Creators Edition）を使用してください。また、Visual Studioのコマンドプロンプトからbashを起動しないでください。そうしないと、CMakeがVC ++を見つけて試してみるかもしれません！

* Unreal on Linuxの実行に関する詳細はどこで確認できますか？
ここから始める：Unreal on Linux
LinuxでUnrealを構築する
Unreal Linuxのサポート
Unreal Cross Compilation