## ウェブスクレイピング型（Windows,Mac,Linux(Ubuntu)で動作確認）
* 板一覧の拡張
* 「read.crxで開く」の sc, open 対応
* 設定画面でhtmlとdatの切り替え
* （『2ch.net/2ch.scに切り替え』というボタンが右のメニューボタン（≡）のドロップダウンに追加される[設定画面で新しいタブにするか選択可]）
 
-----**インストール方法1(推奨)**-----

[[http://eru.github.io/read.crx-2/|http://eru.github.io/read.crx-2/index.html#%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%89%8B%E9%A0%86]]のインストール手順のほうが詳しいです。  
  
1. [[http://eru.github.io/read.crx-2/]]のページ中央、ダウンロードからread.crx_2.0.91.x.crxをダウンロードする。
2. Chrome の拡張機能ページを開き、デベロッパーモードにチェックをする
3. [パッケージ化されていない拡張機能を読み込む...] ボタンをクリックして、1. のフォルダを指定する
 
-----**インストール方法2(非推奨、手間多)**-----

1. read.crx_2.0.91.crx の拡張子を zip に変更して解凍する  
(OS標準のアーカイバでは解凍できないので 7-Zip などを使用すること)
2. [[http://www1.axfc.net/u/3432555]] より read.crx_2.0.91_fix_20150317.zip をダウロードし解凍する
3. 2. で取り出したファイルで 1. のフォルダ内のファイルを上書きする
4. [[設定画面でhtmlとdatの切り替え]]  
   このページをもとに3. のファイルを書き換える
5. 右のメニューボタン（≡）のドロップダウンに「2ch.net/2ch.scに切り替え」ってボタンが追加したいなら、下のように書き換える  
　 [[2ch net sc切り替え]]
5. Chrome の拡張機能ページを開き、デベロッパーモードにチェックをする
6. [パッケージ化されていない拡張機能を読み込む...] ボタンをクリックして、1. のフォルダを指定する
 
 

***

## 串型
備考:セキュリティ面が不安  
Wiki:[[http://prokusi.wiki.fc2.com/]]  
 
### コンパイル済み（Windowsで動作確認）
  
-----**インストール方法**-----  
  
1. クシツールを落とす  
   2chapixy ◆Apixy9FSN2 x64 or x86、要Visual C++ 2012ランタイム (API/webスクレイピング)  
   [[http://www1.axfc.net/u/3438923?key=apixy]]　0.09α (※2015/03/27 22:47 更新)
2. Proxy SwitchySharpを落とす  
   [[https://chrome.google.com/webstore/detail/proxy-switchysharp/dpplabbmogkhghncfbfdeeokoefdjegm]]
3. 2chapixyを起動して設定にある待受ポート(:の後の4つの数字)をメモ
4. SwitchySharpのオプション画面でHTTP Proxyにlocalhost、portにメモった数を入れる。  
   ![](http://i.imgur.com/UL7v4Qw.png)
5. こんなかんじにルールを書く,pink見ないならpinkはいらない  
   ![](http://i.imgur.com/peUMMn9.png)
6. SwitchySharpwをautoにする  
   ![](http://i.imgur.com/uS109Wr.png)
 
  
### コンパイルする（Windowsで動作確認）  
串のセキュリティに不安がある人はソースからコンパイルするこれを使えばOK    
   
2chproxy FiddlerCore + JSCript.Net(+C#) (Win7未満は要.NET) (webスクレイピング)  
[[http://www1.axfc.net/u/3429464]]  
 
導入方法は上とほぼ同じでSwitchySharpのPortを8081にするだけ  
待ち受けポートが被ってて変えたいって時はproxy.csのlistenPort = 8081;を変更  
API串として使いたい場合はPlugin_api_dat.jsにキーを入れる  
 
  
### proxy2ch（Windows,Mac,Linux用）
Wiki（[[http://prokusi.wiki.fc2.com/]]）参照  
 
  
### Fiddlerという無料プロキシを使う（Windowsで動作確認）
備考:MacはAlpha版があるみたいだけど、動作は未検証  
　　 Linux(Ubuntu)の設定ファイルはC#のため、書き換えが難しい  
 
-----**インストール方法**-----  
  
1. [[http://mukiyu.g.ribbon.to/]]  
　 ここの「ローカルプロキシ（Fiddler）でhtmltodat的動作をさせてみるテスト」てのを導入  
　 readme & history を見てFiddlerの設定までやる  
2. OnBeforeResponse.txtの以下の部分を修正
```javascript  
if ((oSession.url.match(/(?:\.2ch\.net|\.bbspink\.com)\/test\/read/)) &&
(oSession.oRequest["USER-AGENT"].Contains("Monazilla"))) //専ブラ以外から（ｒｙ
```
↓  
```javascript
if (oSession.url.match(/(?:\.2ch\.net|\.bbspink\.com)\/test\/read/))
```
3. SwitchySharpにFildderを設定する`localhost　8888`
4. Switch Rules の URL Pattern を`(2ch\.net|bbspink\.com)/(.*)\.dat$`にし、Pattern Typeを`RegExp`にする
5. そしてAuto Switch Mode にする。
 
 
***
## 置き換え型
備考:SCに接続、書き込みはnet、クロールしてるため反映に時間がかかる  
 
-----**インストール方法**-----  
Chrome Web Store からTagMan URL Changer っていう拡張をインストール  
 
右上にアイコンができるので右クリックしてオプション  
Searchてとこに `2ch\.net/(.*)\.dat$`  
Replaceてとこに `2ch.sc/.dat`  
Regexにチェックを入れてSave  
 
 
***
## 直読み型（参考）
[[http://tmkk.undo.jp/]] にある2ch用のUserScript  
シンプルだしChrome上で見るからAdBlockで広告全カットできるのがgood  
ただ巡回できないので常用するには辛い  
でも`read.crxで開く`機能が死んだ今、2chスレに不意に遭遇した時用に  
とりあえず入れとくと便利だと思う  
 
  
## 元レス  
[[元レス]]