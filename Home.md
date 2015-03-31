## ウェブスクレイピング型（Windows,Mac,Linux(Ubuntu)で動作確認）
* 板一覧の拡張
* 「read.crxで開く」の sc, open 対応
* 設定画面でhtmlとdatの切り替え
* （『2ch.net/2ch.scに切り替え』というボタンが右のメニューボタン（≡）のドロップダウンに追加される[設定画面で新しいタブにするか選択可]）
 
-----**インストール方法1(推奨)**-----

1. [[http://eru.github.io/read.crx-2/]]のページ中央、ダウンロードからread.crx_2.0.91.x.crxをダウンロードする。
2. 現段階（03/30）では、「『2ch.net/2ch.scに切り替え』というボタンが右のメニューボタン（≡）のドロップダウンに追加される」ものは、適応されていないので、追加したい場合は、下のように書き換える
　 [[http://pastebin.com/1bDxn3hh]]
3. Chrome の拡張機能ページを開き、デベロッパーモードにチェックをする
4. [パッケージ化されていない拡張機能を読み込む...] ボタンをクリックして、1. のフォルダを指定する
 
-----**インストール方法2(非推奨、手間多)**-----

1. read.crx_2.0.91.crx の拡張子を zip に変更して解凍する(OS標準のアーカイバでは解凍できないので 7-Zip などを使用すること)
2. [[http://www1.axfc.net/u/3432555]] より read.crx_2.0.91_fix_20150317.zip をダウロードし解凍する
3. 2. で取り出したファイルで 1. のフォルダ内のファイルを上書きする
4. [[http://pastebin.com/na8KwNgV]]
   [[http://pastebin.com/XLMvzubG]]
   [[http://pastebin.com/HzZp8qWz]]
   これらをもとに3. のファイルを書き換える
5. 右のメニューボタン（≡）のドロップダウンに「2ch.net/2ch.scに切り替え」ってボタンが追加したいなら、
　 下のように書き換える
　 [[http://pastebin.com/1bDxn3hh]]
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
　 readme & history を見てFiddlerの設定までやってね。
2. OnBeforeResponse.txtの以下の部分を修正
```javascript
if ((oSession.url.match(/(?:\.2ch\.net|\.bbspink\.com)\/test\/read/)) &&
(oSession.oRequest["USER-AGENT"].Contains("Monazilla"))) //専ブラ以外から（ｒｙ
```
↓
```javascript
if (oSession.url.match(/(?:\.2ch\.net|\.bbspink\.com)\/test\/read/))
```
3. SwitchySharpにFildderを設定する
　 「localhost　8888」
4. Switch Rules の URL Pattern を
　 「`(2ch\.net|bbspink\.com)/(.*)\.dat$`」にし、
　 Pattern Typeを「RegExp」にする
5. そしてAuto Switch Mode にする。
 
 

***
## 置き換え型
備考:SCに接続、書き込みはnet、クロールしてるため反映に時間がかかる
 
-----**インストール方法**-----
Chrome Web Store から
TagMan URL Changer っていう拡張をインストール。
 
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
> ・read.crx総合 part.6
> 507 名無しさん [sage] 2015/03/13(金) 19:40:42 ID:WbSUlxxQ(1)返信 (4)
> とりあえず、あんま読まずに適当に勘でだけど。
> app_core.jsの一部を
> reg_board = /<a\shref=(http:\/\/(?!info\.2ch\.net\/)\w+\.(?:2ch\.net|machi\.to)\/\w+\/)(?:\s.*?)?>(.+?)<\/a>/gi;
> ↓
> reg_board = /<a\shref=(http:\/\/(?!info\.2ch\.net\/)\w+\.(?:2ch\.net|machi\.to|open2ch\.net|2ch\.sc)\/\w+\/)(?:\s.*?)?>(.+?)<\/a>/gi;
>  
> url = "h ttp://menu.2ch.net/bbsmenu.html";
> ↓
> url = "h ttp://kita.jikkyo.org/cbm/cbm.cgi/20.p0.m0.jb.vs.op.sc.nb.bb/-all/bbsmenu.html";
>  
> こんな感じに書き換えてみたら、scとopen2chがメニューにはでたけれど、
> scの板は開けるのに、openの方は「板の読み込みに失敗しました」って出てダメだわ…
> いつも読んでるスレがopenのほうが人多いみたいなのでそっち見たいんだよね…
> URL貼り付ければスレ自体は見れるんだけれど、他どこいじればいいのか分からんわぁ
>  
>  
> 559 499 [sage] 2015/03/14(土) 14:52:01 ID:2hjExSl6(1)返信 (24)
> proxy使わなくてもsc経由で使えた(読めた)ので紹介します。
> 書き込みは2ch.netのほうに行くと思う。
>  
> Chrome Web Store から
> TagMan URL Changer っていう拡張をインストール。
>  
> 右上にアイコンができるので右クリックしてオプション
> Searchてとこに 2ch\.net/(.*)\.dat$
> Replaceてとこに 2ch.sc/.dat
> Regexにチェックを入れてSave
>  
> 今までどおりお楽しみください。
>  
>  
> 640 名無しさん [sage] 2015/03/15(日) 19:19:54 ID:zS2UTR4Q(6)返信 (6)
> >>636
> 俺が成功した方法はchromeじゃなくてchromiumだから出来なかったら頑張って
>  
> 1)クシツールを落とす(passはコテハンの前半英字部分を小文字で)
> 2chapixy ◆Apixy9FSN2 x64 or x86、要Visual C++ 2012ランタイム (API/webスクレイピング)
> ttp://www1.axfc.net/u/3430471 v0.07
> 2)Proxy SwitchySharpを落とす
> ttps://chrome.google.com/webstore/detail/proxy-switchysharp/dpplabbmogkhghncfbfdeeokoefdjegm
> 3)2chapixyを起動して設定にある待受ポート(:の後の4つの数字)をメモ
> 4)SwitchySharpのオプション画面でHTTP Proxyにlocalhost、portにメモった数を入れる。
> ttp://i.imgur.com/UL7v4Qw.png
>  
>  
> 5)こんなかんじにルールを書く,pink見ないならpinkはいらない
> ttp://i.imgur.com/peUMMn9.png
>  
>  
> 6)SwitchySharpwをautoにする
> ttp://i.imgur.com/uS109Wr.png
>  
>  
> これでスレを更新するときだけ2chapixy のログが記録されていれば成功
> 串は環境によって自分に合うやつ合わない奴があるみたいなのでここから他のを探す
> ttp://anago.2ch.net/test/read.cgi/software/1426170031/
> 2chapixyは初期設定でHTMLだったはずなのでいじらなければAPIにならない
> APIにしたいときはkeyとか色々必要なので自分で探す
>  
>  
> 646 名無しさん [sage] 2015/03/15(日) 20:01:32 ID:vqW6riyE(6)
> Windowsでだけど、HTMLのやつできたわ。
> （やってるうちに別の方法の書き込み出ちゃってるけどｗｗ）
> Fiddlerっていう無料プロキシを使う方法です。
> LinuxとMacはAlpha版があるみたいだけど、まだ試してない。
>  
> ttp://mukiyu.g.ribbon.to/
>  
> ここの「ローカルプロキシ（Fiddler）でhtmltodat的動作をさせてみるテスト」てのを導入
> readme & history を見てFiddlerの設定までやってね。
>  
> ただし、OnBeforeResponse.txtの以下の部分を修正
> --------
> if ((oSession.url.match(/(?:\.2ch\.net|\.bbspink\.com)\/test\/read/)) &&
> (oSession.oRequest["USER-AGENT"].Contains("Monazilla"))) //専ブラ以外から（ｒｙ
> ↓
>  
> if (oSession.url.match(/(?:\.2ch\.net|\.bbspink\.com)\/test\/read/))
> --------
>  
> SwitchySharp に Filder を設定する
> 　localhost　8888
>  
> Switch Rules の URL Pattern を
> (2ch\.net|bbspink\.com)/(.*)\.dat$
>  
> Pattern Type を RegExp
>  
> んで、Auto Switch Mode にする。
> TagMan URL Changer はオフにしといてね。
>  
> 663 名無しさん [sage] 2015/03/16(月) 00:09:34 ID:.3pfjtCA(3)返信 (29)
> 一応こんな風にすればread.crxのみでもいけるけど
> ウェブスクレイピング禁止ってのがどこまで強制力あるんだろうね
>  
> read.crxの拡張子をzipにして解凍
> 中にあるapp_core.jsを以下のように編集
> 2572 path: tmp[0],
> 2611 reg = /^<dt>\d+.*:(?:<a href="mailto:(.*)">|.*)?<b>(.*)<\/b>.*:(.*)<dd> ?(.*)<br><br>$/;
> 2626 name: regRes[2],
> 2627 mail: regRes[1] || "",
> 2632 if (true || line === "") {
>  
> 2620 regRes = reg.exec(line); の下に追加
> (titleReg = /<h1 .*>(.*)<\/h1>/.exec(line)) && (thread.title = titleReg[1]);
>  
>  
> 695 名無しさん [sage] 2015/03/16(月) 06:02:24 ID:5B5vqvKc(1)
> これが一番安心だしいいな
> >>663 本命
>  
> >>640 串型 備考:セキュリティ面が不安
> >>559 置き換え型 備考:SCに接続、書き込みはnet、クロールしてるため反映に時間がかかる
>  
>  
> 696 名無しさん [sage] 2015/03/16(月) 06:31:14 ID:lkAZaRRM(1)
> 串のセキュリティに不安がある人はソースからコンパイルするこれを使えばOK
>  
> 2chproxy FiddlerCore + JSCript.Net(+C#) (Win7未満は要.NET) (webスクレイピング)
> ttp://www1.axfc.net/u/3429464
>  
> 導入方法は>>640とほぼ同じでSwitchySharpのPortを8081にするだけ
> 待ち受けポートが被ってて変えたいって時はproxy.csのlistenPort = 8081;を変更
> API串として使いたい場合はPlugin_api_dat.jsにキーを入れる
>  
> read.crxで使う串としては非常に安定してるんでオススメ
>  
>  
> 698 名無しさん [sage] 2015/03/16(月) 08:02:15 ID:AO1DwhNE(11)返信 (6)
> >>694
> 深夜のテンションでやるとダメですね(´・ω・`)
>  
> ttp://paste.ubuntu.com/10606655/
>  
> >>663 さんのを元にscとかopen2chでも読めるようにしたものです。
>  
> 2546〜2722行目を元ファイルの2546〜2649行目にコピペするといいです。
>  
>  
> 708 名無しさん [sage] 2015/03/16(月) 10:58:06 ID:QHLFGesU(7)返信 (3)
> >>507さんの修正にopenのスレ一覧を開く処理を追加してみました
> jquery.min.js内部の処理が原因らしいけど、なんかやばそうなので
> openの場合はhtmlを取得するように変更しています
>  
> 1458行目からの
> case "livedoor.jp":
> case "shitaraba.net":
> return {
> path: "h ttp://jbbs.shitaraba.net/" + tmp[3] + "/" + tmp[4] + "/subject.txt",
> charset: "EUC-JP"
> };
> default:
> return {
> path: "h ttp://" + tmp[1] + "/" + tmp[3] + "/subject.txt",
> charset: "Shift_JIS"
> };
>  
> を以下のように
> case "livedoor.jp":
> case "shitaraba.net":
> return {
> path: "h ttp://jbbs.shitaraba.net/" + tmp[3] + "/" + tmp[4] + "/subject.txt",
> charset: "EUC-JP"
> };
> // 追加 ここから
> case "open2ch.net":
> return {
> path: "h ttp://" + tmp[1] + "/" + tmp[3] + "/subback.html",
> charset: "utf8"
> };
> // 追加 ここまで
> default:
> return {
> path: "h ttp://" + tmp[1] + "/" + tmp[3] + "/subject.txt",
> charset: "Shift_JIS"
> };
>  
> 1495行目からの
> default:
> bbs_type = "2ch";
> reg = /^(\d+)\.dat<>(.+) \((\d+)\)$/gm;
> base_url = "h ttp://" + tmp[1] + "/test/read.cgi/" + tmp[3] + "/";
>  
> を以下のように
> default:
> bbs_type = "2ch";
> reg = /^(\d+)\.dat<>(.+) \((\d+)\)$/gm;
> // 追加 ここから
> if (tmp[2] === "open2ch.net") {
> reg = /^<a href="\/test\/read\.cgi\/\w+\/(\d+)\/.*">\d+: (.*) \((\d+)\)<\/a>$/gm;
> }
> // 追加 ここまで
> base_url = "h ttp://" + tmp[1] + "/test/read.cgi/" + tmp[3] + "/";
>  
>  
> 行番号はいずれもオリジナルファイルのものです
> 書き込みの制限を回避するためにhttpのhとtの間にスペースがあるので注意
>  
>  
> 773 名無しさん [sage] 2015/03/17(火) 00:53:38 ID:X7e/ybPU(3)返信 (10)
> こんなかんじでどうかな
> 2611 reg = /^<dt>\d+.*:(?:<a href="mailto:([^<>]*)">|<font [^>]*>)?<b>(.*)<\/b>.*:(.*)<dd> ?(.*)<br><br>$/;
>  
> まとめると下みたいなかんじ
>  
> read.crxの拡張子をzipにして解凍
> 中にあるapp_core.jsを以下のように編集
> 2572 path: tmp[0],
> 2611 reg = /^<dt>\d+.*:(?:<a href="mailto:([^<>]*)">|<font [^>]*>)?<b>(.*)<\/b>.*:(.*)<dd> ?(.*)<br><br>$/;
> 2626 name: regRes[2],
> 2627 mail: regRes[1] || "",
> 2632 if (true || line === "") {
>  
> 2620 regRes = reg.exec(line); の下に追加
> (titleReg = /<h1 .*>(.*)<\/h1>/.exec(line)) && (thread.title = titleReg[1]);
>  
>  
> 780 名無しさん [] 2015/03/17(火) 01:17:31 ID:/ox8LTsI(3)返信 (2)
> みんな.netの方見てるっぽいし、必要とする人がいるかどうかわからないけれど…
> もらってばかりいるのは悪いのでせめてひとつでもお返しを、ということで。
>  
> 2chのスレをブラウザで開いた時右上にでる「read.crx 2で開く」という小さなダイアログを
> csとopenのページでも表示させる方法でも。
>  
> manifest.jsonの
> "content_scripts" : [
> {
> "matches" : [
> "h ttp://*.2ch.net/*",
> "h ttp://jbbs.shitaraba.net/*",
> "h ttp://*.machi.to/*"
> ],
> "js" : ["/cs_addlink.js"]
> },
> ここがリンク追加のスクリプトが動作するURLのフィルタっぽいので
> "h ttp://*.open2ch.net/*",
> "h ttp://*.2ch.sc/*",
> この辺を追加。
>  
> その上で、cs_addlinks.jsの条件マッチとして頭のほうにある
> regs = [/^http:\/\/(?!find|info|p2)\w+\.2ch\.net\/\w+\/(?:index\.html)?(?:#\d+)?$/, ...];
> の最後、];の前に,で区切って追加したいURLのマッチ式を追加
>  
> 正規表現はマニュアル見ながらじゃないと分からない程度の知識しかないので、他の条件のコピペだけれど…
> こんな感じでとりあえず動いてるっぽい。っぽい。
> (scの各板のトップ)
> /^http:\/\/(?!find|info|p2)\w+\.2ch\.sc\/\w+\/(?:index\.html)?(?:#\d+)?$/
> (scの各スレ)
> /^http:\/\/\w+\.2ch\.sc\/test\/read\.cgi\/\w+\/\d+/
> (openの各板のトップ)
> /^http:\/\/(?!find|info|p2)\w+\.open2ch\.net\/\w+\/(?:index\.html)?(?:#\d+)?$/
> (openの各スレ)
> /^http:\/\/\w+\.open2ch\.net\/test\/read\.cgi\/\w+\/\d+/
>  
>  
> 785 780 [] 2015/03/17(火) 01:39:21 ID:/ox8LTsI(3)返信 (3)
> ちゃんと勉強しました。
>  
> >>780のcs_addlink.jsは
> ここの
> regs = [/^http:\/\/(?!find|info|p2)\w+\.2ch\.net\/\w+\/(?:index\.html)?(?:#\d+)?$/, /^http:\/\/\w+\.2ch\.net\/test\/read\.cgi\/\w+\/\d+/,...
> は最初の2つの要素を
> regs = [/^http:\/\/(?!find|info|p2)\w+(?:\.2ch\.net|\.2ch\.sc|\.open2ch\.net)\/\w+\/(?:index\.html)?(?:#\d+)?$/, /^http:\/\/\w+(?:\.2ch\.net|\.2ch\.sc|\.open2ch\.net)\/test\/read\.cgi\/\w+\/\d+/,...
> こう書き換えるのがスマートっぽい。っぽい。
>  
>  
> 825 名無しさん [sage] 2015/03/17(火) 21:44:21 ID:3RAOg3dg(5)返信 (3)
> 修正をまとめてみた
>  
> 内容は
> >>507, >>708 の板一覧の拡張
> >>663, >>698, >>773 の html 形式での読み込み
> >>780, >>785 の「read.crxで開く」の sc, open 対応
>  
> インストール方法
> 1. read.crx_2.0.91.crx の拡張子を zip に変更して解凍する
> (OS標準のアーカイバでは解凍できないので 7-Zip などを使用すること)
> 2. ttp://www1.axfc.net/u/3432555 より read.crx_2.0.91_fix_20150317.zip をダウロードし解凍する
> 3. 2. で取り出したファイルで 1. のフォルダ内のファイルを上書きする
> 4. Chrome の拡張機能ページを開き、デベロッパーモードにチェックをする
> 5. [パッケージ化されていない拡張機能を読み込む...] ボタンをクリックして、1. のフォルダを指定する
>  
>  
> 835 名無しさん [sage] 2015/03/19(木) 06:14:36 ID:Ij2U6bD6(4)
> >>825のソースを元にして設定画面でhtmlとdatの切り替えを出来るようにしてみた
>  
> view/config.htmlの215行目の下に以下を追加
> <section>
> <h2>2ch.netのスレッド読み込み形式</h2>
> <div>
> <label>
> <input checked class="direct" name="format_2chnet" type="radio" value="html">
> html形式
> </label>
> <br>
> <label>
> <input class="direct" name="format_2chnet" type="radio" value="dat">
> dat形式(要Proxy)
> </label>
> </div>
> </section>
>  
>  
> app.jsの303行目
> user_css: ""
> };
>  
> (変更後) ※303行目の行末にカンマを追加すること
> user_css: "",
> format_2chnet: "html"
> };
>  
>  
> app_core.jsの2584行目
> case "2ch.net":
> return {
> //path: "h ttp://" + tmp[1] + "/" + tmp[3] + "/dat/" + tmp[4] + ".dat",
> path: tmp[0],
> charset: "Shift_JIS"
> };
>  
> (変更後) ※h ttp:の間のスペースは削除すること
> case "2ch.net":
> if (app.config.get("format_2chnet") === "dat") {
> return {
> path: "h ttp://" + tmp[1] + "/" + tmp[3] + "/dat/" + tmp[4] + ".dat",
> charset: "Shift_JIS"
> };
> } else {
> return {
> path: tmp[0],
> charset: "Shift_JIS"
> };
> }
>  
>  
> app_core.jsの2621行目 (上の変更後なら2627行目)
> case "2ch.net":
> return Thread._parseNet(text);
>  
> (変更後)
> case "2ch.net":
> if (app.config.get("format_2chnet") === "dat") {
> return Thread._parseCh(text);
> } else {
> return Thread._parseNet(text);
> }
>  
>  
> 843 名無しさん [sage] 2015/03/19(木) 11:04:20 ID:Ij2U6bD6(4)返信 (2)
> >>842
> ttp://pastebin.com/na8KwNgV
> ttp://pastebin.com/XLMvzubG
> ttp://pastebin.com/HzZp8qWz
>  
> これでええんか
>  
> 897 名無しさん [sage] 2015/03/22(日) 21:10:26 ID:lxTY5NzU(1)返信 (5)
> ttp://pastebin.com/xDnYw5fw
> こんな感じに書き換えて、簡単にnetとscを切り替えれるようにしようとしたけれど、
> うまく動作しない…
>  
> あと、ここまでのもののインストール方法とかをまとめてみた
> ttp://pastebin.com/RYxvQCaC
>  
> 902 897 [sage] 2015/03/23(月) 20:16:58 ID:L0F8WnBE(2)返信 (1)
> >>898
> ごめんな…
> javascriptをちゃんと使うの初めてだから…
>  
> ttp://pastebin.com/8wBUnAqd
> これでできたわ
> 右のメニューボタン（≡）のドロップダウンに
> 「2ch.net/2ch.scに切り替え」ってボタンが追加される
>  
> 914 名無しさん [sage] 2015/03/25(水) 00:28:01 ID:2LRXG4Fs(3)返信 (14)
> いままでの分を元ソースに反映したりして、一応継続リリースできる環境を作りました。
> ttp://eru.github.io/read.crx-2/
>  
> 基本的には動かなくなった時だけ対応するかも、
> （たぶんスレの有志の人のほうが早く対応しそう）しれません。
>  
> 動かなくなったり、新しい機能を追加したら、
> PullRequestくれるとみんなで幸せを分け合えるかと思います。