インストール
====

## 概要
このツールは __Blender__ というオープンソースの3DCGソフトウェアのアドオン(プラグイン)です。  
よって先にBlenderのインストール、次にこのアドオンと順番に導入していく必要があります。  
ここではその手順を説明していきます。

## Blenderのインストール
Blenderはこのアドオンが作成された後も日々更新をし続けており、  
どのバージョンをインストールするかは意外と重要です。  
常に最新を保てばいいと言うものではなく、できれば複数のバージョンを  
PC内にインストールできるように準備した方が良いでしょう。  
よってここではBlenderのインストールは「インストーラー版」ではなく、  
「 __ポータブル版__ 」の導入手順を説明していきます。

#### どのバージョンのBlenderをインストールするか決める
このwikiを書いた時点では、Blenderの最新バージョンは「__2.78c__」です。  
アドオン作者も現在はこのバージョンで開発・作業しているので、  
このバージョンのポータブル版をインストールすれば問題ないでしょう。  

(ただし、今後のBlenderの更新で最新バージョンが「2.8」などになった場合は注意してください。)  
(APIの仕様変更によってこのアドオンが上手く動作しない可能性があります。)

#### Blenderをダウンロードする
まず、[Blenderの過去バージョン一覧](http://download.blender.org/release/)にアクセスしましょう。  
初期のものから最新のバージョンまで、すべてをダウンロードすることができます。  
この中から目的のバージョンをクリックします。(今回は2.78)  
![](images/Installation/release-page.jpg)  
同バージョン内でもサブバージョン・対応OSなどによってファイルが別れています。  
2.78・2.78a・2.78b・2.78cとありますが、  
新しいほどバグが修正されている可能性が高いので「 __2.78c__ 」を選びましょう  
そして、カスタムメイド3D2をプレイしているということはOSは「Windows」。  
32bit版と64bit版がありますが、64bit対応OSを使っているという自覚があれば64bit、  
よく分からない場合は32bit版を選ぶのが無難でしょう。  
そして拡張子が.msiと.zipのものがありますが、msiがインストーラー版、zipがポータブル版です。  
 __今後のためにポータブル版__ (.zip)を選びましょう。  
![](images/Installation/release-version-page.jpg)  
(ダウンロード方法はブラウザによって異なりますので割愛します。)

#### Blenderをインストールする
先ほどダウンロードしたzipファイルを解凍してください。  
そして解凍されたファイル群を配置するのですが、名前の通りポータブル版ですので  
PC内のどこに置いておいても動作するはずです。  
ただある程度アクセスしやすくし、場所を忘れないためにも  
`C:\Program Files\Blender Foundation\Blender 2.78c\blender.exe`  
などといった配置にするのが無難でしょう。

#### Blenderの日本語化
[Blenderの利用ガイド](https://blender.jp/modules/docs/index.php?content_id=2)などを参照してください。

## Blender-CM3D2-Converterのインストール

#### Converterのダウンロード＆解凍
[ここ](https://github.com/CM3Duser/Blender-CM3D2-Converter/archive/master.zip)からzipファイルをダウンロード・解凍してください。  
フォルダ直下に「README.md」というファイルがありますが、見ての通りただの説明書ですので必要ありません。  
#### Converterの配置
「CM3D2 Converter」フォルダを適切な場所にコピーします。  
ポータブル版Blenderでのアドオンの配置可能な場所は2つあります。  

###### Blenderインストール場所の直下
`(Blenderインストールフォルダ)\scripts\addons\CM3D2 Converter`  
* メリット
  * 同じBlenderバージョン同士をインストールしていても違うアドオンを導入できる
* デメリット
  * 元から多数のアドオンが入っているため管理しにくい

###### ユーザー設定フォルダ(AppData)
`C:\Users\(ユーザー名)\AppData\Roaming\Blender Foundation\Blender\(バージョン)\scripts\addons\CM3D2 Converter`  
* メリット
  * 最初はフォルダが空なためどのアドオンを手動で導入したか一目瞭然
  * Windowsのユーザーアカウントごとにアドオンを管理できる
* デメリット
  * Blenderバージョンが同じだと強制的に同じアドオンを共有する
  * フォルダを自分で作成する必要がある

一長一短ですが、作者は後者(AppData)への配置を推奨します。  

#### Converterの有効化
ファイル(フォルダ)を配置しただけでは基本的にアドオンを使用できません。  
Blender内で有効にする必要があります。  
###### Blenderの起動
Blenderをインストールした場所の「 __blender.exe__ 」をダブルクリックしましょう。
###### アドオン管理画面を表示
`ファイル → ユーザー設定`  
![](images/Installation/blender-userpreferences.jpg)  
`「アドオン」タブ → 「cm3d2」で検索 → Converterにチェック(有効化) → ユーザー設定の保存`  
![](images/Installation/blender-enable-converter.jpg)  

#### Converterが有効になったか確認
`ファイル → インポート → CM3D2モデル (.model)`  
![](images/Installation/blender-check-enabled.jpg)  
このように表示されていればインストール成功です。  
お疲れ様でした。
