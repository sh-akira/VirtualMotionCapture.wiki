{{toc}}

# LIV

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


## Others

* AMD Radeonグラフィックカードでは動きません (LIV v0.x)
   * LIV v1.x 以降で動作するように対応