# *以下、書きかけ*

# UDP4500_Canceller

# 目的
VPN機能付きUPnP対応ルータ配下でどこでもMyMac(Back To My Mac; BTMM)とVPN機能を併用するためにUPnP設定を調整する。
ルータ&AirMac機器と同一NW内にある別端末(Mac or RaspberryPiを想定)上で本スクリプトを実行する。

### 想定する具体的環境
- フレッツ光HGW「PR-500MI」
  - PPPoEが動いている
  - VPNサーバ機能が有効
- Apple TimeCapsule
  - PR-500MI配下
  - どこでもMyMac機能(ファイル共有)が有効
- Raspberry Pi
  - PR-500MI配下、TImeCapsuleと同一サブネット内。
  - 本スクリプトをcrondで定期実行

# 使い方
`UDP4500_Canceller.php [options]`
- _-x_ UPnP設定変更を行う。指定しない場合には情報表示のみ行って設定変更を実行しない
- _-q_ 表示抑制。cronにて実行する場合に指定することを想定。
- _-h_ ヘルプメッセージ表示。(現状未実装)

# 想定している事象
どこでもMyMac(TimeCapsule内のファイルをインターネット越しに利用するファイル共有)を利用するためには
TimeCapsuleをUPnP対応ルータ配下におく必要がある。
しかし、フレッツ光のホームゲートウェイ(HGW)であるPR-500MIでは、
UPnPに対応したルーターであるにもかかわらず
ファイル共有が利用できない事象が発生する。
(外部NW上のMacのFinderに共有ディスクとして表示されるが、接続できない状態となる)

これは、UPnPにより設定されたどこでもMyMacで使うポートマッピング情報が
ルータ本体のVPN機能と競合し、正しくポート転送されないために発生する(*と思われる*)。

具体的には、UPnPにより WAN側:UDP45000→TimeCapsul:UDP4500 のポートマッピングが設定されているにもかかわらず、
PR-500MIのVPN機能が有効である場合にはVPN機能自身がUDP4500を着信してしまい、TimeCapsule宛に転送されない。
(設定されたポートマッピングが動作しない)

# 動作
- 4500/UDPに対するUPnP設定が**ある**場合
  - UPnP設定が本APによる設定である場合：
    - その状態を維持するため、UPnP設定情報を再送することにより更新する。
  - UPnP設定が本APによる設定でない場合：
    - 他の機器(どこでもMyMac機器である可能性がある)が4500/UDPを使用中と思われる。
    - 一旦、本APにより他機器のUPnP設定を削除し、改めて本APにより、ダミーのUPnPエントリーを設定する。
    - これにより「他の機器」は次回UPnP情報を更新した際に4500/UDP以外のポートを利用するようになる。
- 4500/UDPに対するUPnP設定が**ない**場合
  - 本APにより、ダミーのUPnPエントリーを設定する。
    - これにより他機器(TimeCapsule)が4500/UDP以外のポートを利用するようになる。

### 補足
`upnpc -l`またはPR-500MIのUPnPテーブルから観察した挙動は以下のとおり。

1. NGな状態

|プロトコル|WAN側ポート||LAN側端末|LAN側端末の宛先ポート|サービス名|
|:--:|:--:|:--:|:--:|:--:|:--:|
|UDP|4500|→|TimeCapsule|4500|iC4500|
|UDP|4501|→|AirMacExpress|4500|iC4501|

TimeCapsule宛のどこでもMyMac用通信が4500/UDPを使っている。
VPNと競合し使えない。
AirMacExpressはポート4501なので外部NWから接続できる。
(AirMacユーティリティーから接続でき、設定変更画面を開ける)

2.本スクリプトを実行

|プロトコル|WAN側ポート||LAN側端末|LAN側端末の宛先ポート|サービス名|
|:--:|:--:|:--:|:--:|:--:|:--:|
|UDP|4500|→|RaspberryPi|4500|libminiupnpc|
|UDP|4501|→|AirMacExpress|4500|iC4501|

RaspberryPi上で本スクリプトを実行すると、TimeCapsule宛の4500を削除し
ダミー設定を追加する。
このときのService Descriptionはupnpcコマンドのバージョンによって異なる。
Mac brew版(-eオプションが使える場合)は「UDP4500 Canceller」、
RaspberryPi apt-get版(-eオプションが使えない場合)は「libminiupnpc」となる。

3.その後のOK状態

|プロトコル|WAN側ポート||LAN側端末|LAN側端末の宛先ポート|サービス名|
|:--:|:--:|:--:|:--:|:--:|:--:|
|UDP|4500|→|RaspberryPi|4500|libminiupnpc|
|UDP|4501|→|AirMacExpress|4500|iC4501|
|UDP|4502|→|TimeCapsule|4500|iC4502|

その後放置するとTimeCapsuleのUPnP更新動作がおきる。
TimeCapsuleは、まず以前のポート(UDP4500)での更新を試みる。
しかしルータからは別サービスにて使用中との応答があるため、
ポート番号を+1しながら最初の空きポートである4502を利用することとなる。



