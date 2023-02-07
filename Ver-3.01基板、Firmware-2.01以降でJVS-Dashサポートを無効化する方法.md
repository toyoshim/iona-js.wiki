# Ver 3系の基板におけるファームウェアアップデートについて
IONA-USやIONA-SBではファームウェアアップデートを通してexA-Arcadia向けJVS Dashのサポートを追加しています。
IONA-JSでは現行のVer 3系の基板でファームウェアアップデートは提供していません。これはVer 2系の基板がUSBを通じたアップデートなのに対し、Ver 3系ではマイコンにARMを使っており、SWDという開発者向けのインタフェースしか持っておらず、一般ユーザーには難しいと判断したためです。

# JVS Dashへの対応
そのような理由で、Ver 3系の基板では出荷時にFirmware 2.01以降が書かれた場合のみJVS Dashをサポートしています。
ただし過去の基板と互換性をとればよいJVSとは違い、JVS Dashをサポートするタイトルは今後増えると思われます。
万が一将来のタイトルでJVS Dash周りで互換性問題が生じた時のため、JVS Dashサポートを無効化し、旧来のJVSモードで動作させる方法を組み込んでおくことにしました。

# 無効化方法
![](https://raw.githubusercontent.com/wiki/toyoshim/iona-js/imgs/js3_dash_disabler.jpg)
写真のSWDという領域に見えるVCCとDATの2つの端子をショートさせて下さい。この状態で起動するとJVS Dashが無効化されます。

# JVS Dashサポートの有無の確認
IONA-JSではJVS Dashサポート時には、機器名としてIONA-JS'を名乗っています。無効化がうまくいっている場合にはこの機器名がIONA-JSになりますので、確認の目安としてご利用下さい。