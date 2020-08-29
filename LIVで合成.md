# LIVで合成
## [よくある質問と回答に戻る](よくある質問と回答)

## LIVでexternalcamera.cfgファイルのインポートをしても位置がずれる
* バージョンv2.0.0から互換性がなくなりそのまま読み込むことができなくなりました
* 対応方法:
    * １． LIVのexternalcamera.cfgファイルをインポートで、「空のファイル」をロードする。これによりLIVの仮想トラッカーの位置がゼロになる
    * ２． バーチャルモーションキャプチャーから、「LIV Virtual Camera」を選択し「externalcamera.cfgの書き出し」を行う
    * ３． 書き出したexternalcamera.cfgファイルをLIVにロードさせる。位置が一致したカメラアングルになる
* 原因
    * LIV v2.0.0 では、externalcamera.cfgファイルを0地点からのオフセットとして再計算するようになったため
    * バーチャルモーションキャプチャーはあくまでもLIV Virtual Cameraを基準にしてオフセット位置をexternalcamera.cfgファイルに出力します
         * externalcamera.cfgファイルの本来の仕様の通りです

## LIVのexternalcamera.cfgファイルをインポート/エクスポートする項目が見当たらなくなった
* バージョンv1.0.0へのアップデートによってデフォルトでは表示されなくなりました
* 下記の通り、Detailsにチェックを入れてください
<blockquote class="twitter-tweet" data-lang="ja"><p lang="ja" dir="ltr">
<a href="https://www.youtube.com/watch?v=M_-OUxb15q0">https://www.youtube.com/watch?v=M_-OUxb15q0</a><br>
<a href="http://www.youtube.com/watch?v=M_-OUxb15q0"><img src="http://img.youtube.com/vi/M_-OUxb15q0/hqdefault.jpg" ></a>
</p>&mdash; 猫井夕菜（ゆうな） (<a href="https://www.twitter.com/nekoi7yu">@nekoi7yu</a>)  <a href="https://creativecommons.org/licenses/by/3.0/deed.ja">CC BY</a> </blockquote>

## "MIXED REALITY POWERED BY LIV"のメッセージを消したい
LIVを立ち上げた直後のJoin DiscordでLIV公式のDiscordに参加し、remove-watermarkチャンネルのアンケートに答えると貰えるキーをSteam内のゲーム-Steamでアイテムを有効化すると消せます。

## 動作が重い
* LIV自体の推奨動作環境自体が最新のi7とGTX1080です。そのうえでバーチャルモーションキャプチャーや録画を動かすので相応のスペックが必要です。  
* こちらでの動作確認環境はi7 8700K + GTX1080tiです。それでもChromeを開いていたりするとカクつく場合があります。録画もハードウェアエンコードを選択するなど、CPUパワーになるべく負荷を掛けないようにする必要があります。
* GEFORCE Experience などゲーム最適化アプリによる設定値は**ゲームしか**動かさない前提で画質設定を行います。そのため、負荷を調整して録画アプリやバーチャルモーションキャプチャーが動作する余裕を作る必要があります。
* 以下の動画では、処理落ちの有無を確認しながらグラフィック設定を調整する方法を紹介しています。
<blockquote class="twitter-tweet" data-lang="ja"><p lang="ja" dir="ltr">BeatSaber が重いときの対応方法 -配信・録画利用時にも使えるテクニック-<br> --- <br>最適なグラフィック設定にしてくれるというGEFORCE Experience。どーいうわけか処理落ちする値に変更されてしまいました…😥 <br>ツールを用いて最適な値を調べる方法について紹介しちゃいます👍<br>
<a href="https://www.youtube.com/watch?v=kU-2k-Fyxcw">https://www.youtube.com/watch?v=kU-2k-Fyxcw</a><br>
<a href="http://www.youtube.com/watch?v=kU-2k-Fyxcw"><img src="http://img.youtube.com/vi/kU-2k-Fyxcw/hqdefault.jpg" ></a>
</p>&mdash; 猫井夕菜（ゆうな） (<a href="https://www.twitter.com/nekoi7yu">@nekoi7yu</a>) </blockquote>

## LIVにゲーム画面が表示されず真っ黒
* ゲームは別で起動せずに、LIV上からLaunchを押して実行してください
* 上記で改善しない場合、externalcamera.cfgをゲームフォルダに置いてゲームを別で起動してから、LIV上でマニュアルで合成することもできます。詳細は下記のTogetterまとめを参照してください。<br>
<a href="https://togetter.com/li/1344214">【バーチャルモーションキャプチャー+LIVでMR合成する方法（マニュアル編）】</a>
* AMD Radeonグラフィックボードでは動きません
* Oculus版ゲームは動きませんSteamでOpenVRで動作する場合のみ
* 内蔵GPUとグラフィックボード両方にモニタが接続されてる場合、LIVに限らずゲームにおいては様々なトラブルが発生します。モニタはグラフィックボードのみに接続してください。
* ノートPCのみに発生する不具合が確認されています。タスクマネージャーを開いて「プロセス」タブの右端の「GPUエンジン」を確認してください。この項目でLIVとVRゲームが別の数字を表示している場合、正常に動きません。その場合、以下の手順を試してください<br>
まず、以下のページを読み「高パフォーマンス NVIDIA プロセッサ」をグローバル設定で選択する所まで進めてください。<br>
<a class="twitter-moment" href="https://xn--pc-mh4aj6msdqgtc.com/column/nvidia-ctrl-panel.html">「ゲーム用ノートPCにおすすめのNVIDIAコントロールパネル設定」</a><br>
それでも改善されない場合、以下のページを読み、LIV+バーチャルモーションキャプチャー+VRゲームを「高パフォーマンス」に設定してください。<br>
<a class="twitter-moment" href="https://pc-karuma.net/windows-10-high-performance-gpu/">「Windows10 - グラフィックの設定（アプリごとに使用するGPUを選択）」</a>

## LIVにアバターが表示されない
* バーチャルモーションキャプチャーの詳細設定内の仮想Webカメラを有効にするチェックを入れてください
* LIV側に解像度が違うエラーが表示されている場合、バーチャルモーションキャプチャーの詳細設定から正しい解像度を選択してください
* VMC_Cameraの解像度選択で、ARGBの解像度を選択している場合、XRGBに変更してください。
* AMD Radeonグラフィックカードでは動きません
* 内蔵GPUがある場合LIVが内蔵GPUで起動してしまう場合があります。モニターをグラフィックボードに接続しているもののみにするか、Nvidiaコントロールパネルからグラフィックボードの使用を強制してください。現在どのGPUで実行されているかはタスクマネージャで見ることが出来ます。バーチャルモーションキャプチャーとLIVとゲーム全て同じグラフィックボードで動作している必要があります。

## LIVのカメラリストにVMC_Cameraが表示されない
バーチャルモーションキャプチャーの詳細設定画面から仮想カメラのインストールを先に行ってください

## LIVの仮想コントローラーがエラーで選択できない
* LIV立ち上げ直後のVirtual Camera DriverのInstallをしてください
* SteamVRがセーフモードの場合ドライバが読み込まれない為エラーになります。セーフモードは必ず解除してください。

## LIVの仮想コントローラーがInstallしてもSteamVRに表示されず選択できない
* コントローラーが2本とも電源入っているか確認してください
* LIVのLaunch Compositorをしているか確認してください
* LIVを標準のCドライブから別の場所に移動すると仮想コントローラーを認識しなくなります。  
　その場合はC:\Users\ユーザー名\AppData\Local\openvrフォルダにある  
　openvrpaths.vrpathファイルをold_openvrpaths.vrpath等に名前を変更して、SteamVRとLIVを再起動後に  
　再度Installボタンからやり直してください。  

## Conflictと表示されてLIVの仮想コントローラーがインストールできない
* LIVのインストール先を変更した場合に発生します。(SteamでLIVをアンインストールしてから別の場所にインストールしても発生します)
* 回避するにはLIV上でSteamVR DriverのUninstallを行ってからSteamでLIVをアンインストールして新しい場所にインストールしてください。
* すでにConflictになってしまった場合はConflictボタンを押すとドライバを上書きするか尋ねられるのでOKを選ぶと修正されます。

## LIVでBeatSaberを実行するとカメラが点滅する/LIVにBeatSaberが表示されない
* CameraPlus MOD をインストールしているとLIVのカメラと競合します。MODを削除してください。

## LIVとバーチャルモーションキャプチャーの位置が合わない
* カメラの調整はexternalcamera.cfgのみで行えます。バーチャルモーションキャプチャーのフリーカメラでまずは向けたい方向を向けてください。バーチャルモーションキャプチャーのカメラが仮想カメラの位置になります。位置が決まったらexternalcamera.cfgを出力してください。externalcamera.cfg出力後、バーチャルモーションキャプチャーのカメラを動かしてもLIVの画面は動きません。カメラを動かすたびに必ずexternalcamera.cfgの出力を行ってください。
* カメラ調整はキャリブレーション後に行ってください。externalcamera.cfgのインポートを行う場合もキャリブレーション後に行ってください。
* Youtubeに解説動画があります。
    * バーチャルモーションキャプチャーにおけるカメラの画作りの手順 ～LIVと組み合わせてBeatSaberを録画しよう～ 
<blockquote class="twitter-tweet" data-lang="ja"><p lang="ja" dir="ltr">バーチャルモーションキャプチャーにおけるカメラの画作りの手順 ~LIVと組み合わせてBeatSaberを録画しよう~<br>ドキュメントだけでは分かりにくい部分について、補足も兼ねて簡単な解説動画を作成しました🙏<br>全ての解説は以下のYoutubeからご確認ください。<br>
<a href="https://www.youtube.com/watch?v=rjiKBjc70kM">https://www.youtube.com/watch?v=rjiKBjc70kM</a><br>
<a href="http://www.youtube.com/watch?v=rjiKBjc70kM"><img src="http://img.youtube.com/vi/rjiKBjc70kM/hqdefault.jpg" ></a>
</p>&mdash; 猫井夕菜（ゆうな） (<a href="https://www.twitter.com/nekoi7yu">@nekoi7yu</a>) </blockquote>

## ゲームを起動すると片方のハンドコントローラーが認識せず片手だけになってしまう
* LIVの仮想コントローラーが「ハンドコントローラー」と誤認識されている可能性があります。
* LIVには、仮想コントローラーの他に「仮想トラッカー」を選択することができます。切り換えて試してみてください。

## LIVのカメラの解像度に同じ解像度が複数ある
* 基本的にどれを選んでも問題ないです。動くものを選択してください。二つ同じ解像度が並んでいる場合は二つ目をとりあえず選んでください。解像度はバーチャルモーションキャプチャーの詳細設定で選択したものと同じものを選んでください。60Hz(60fps)を通常は選択します。

## 録画すると重い
* LIV自体が重いのでスペック不足の可能性があります
* CPUエンコードにすると処理能力不足になる場合があるのでハードウェアエンコードNVENC等に変えてください

## Oculus Riftでなんかうまくいかない
* 「LIVにゲーム画面が表示されず真っ黒」の項にもあるとおり、Oculus専用ソフトだと正しく動きません。SteamVR対応ソフトでお試しください。
* SteamVR対応ソフトでも、Oculus専用モードで起動してしまって正しく動かないことがあります。対処法は下記のTogetterまとめを参照してください。  
* **Audica等のゲームで合成ができない場合もこの対処法です**  
SteamライブラリからAudicaのプロパティ開いて[一般]起動オプションに“-vrmode openvr”と入力  
<a href="https://togetter.com/li/1344202">【Oculus Rift+バーチャルモーションキャプチャー+LIVでMR合成する方法】</a>

# VRゲーム・アプリ固有のよくある質問
## H3VRとLIV合成をする際に位置が合わない
H3VR側のバグでゲーム内に3本目のコントローラーが出現するバグがあり現在合成位置が合いません。**ゲーム側の修正を待ってください。**
  
## Racket FuryとLIV合成をする際に位置が合わない
* **Racket Fury側の最近の更新で合成が正しく出来なくなりました
  * **ゲーム側の修正を待ってください**
  * 過去のバージョンをインストールすると合成することは出来ます(ノーサポートです)。    
* 通常モードに戻すにはゲームのフォルダに生成されているexternalcamera.cfgを削除してください  