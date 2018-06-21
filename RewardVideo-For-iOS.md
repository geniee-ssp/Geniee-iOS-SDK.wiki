## iOS動画リワードの実装


動画リワード広告とは、アプリ内で使用可能なアイテムやポイントをユーザーに付与する代わりに、約15秒〜30秒程度の動画広告を表示する広告フォーマットです。 
GenieeSDKでは、メディエーション機能により各アドネットワークの動画リワード広告を表示します。

## 実装準備

ネイティブ広告の実装準備は、下記スタートガイドから行ってください。
Geniee SDK をプロジェクトにインストールする必要があります。
[スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

- 各アドネットワーク用SDK,アダプター
動画リワードでは配信で使用するアドネットワーク毎のSDKの設定とアダプターの設定が必要です。
以下よりアドネットワークのリンクから導入方法を参照して下さい。

| アドネットワーク　　　　　　　　　　　　　 | 検証済みバージョン　　　　|
|:-----------|------------:|
| [maio](RewardVideo-Ad-Integration-ADNW-Maio-For-iOS) | 1.3.0 |
| [AppLovin](RewardVideo-Ad-Integration-ADNW-Applovin-For-iOS) | 5.0.1 | 
| [Unity Ads](RewardVideo-Ad-Integration-ADNW-UnityAds-For-iOS) | 2.2.1 | 
| [AdColony](RewardVideo-Ad-Integration-ADNW-AdColony-For-iOS) | 3.3.4 | 
| [CAReward](RewardVideo-Ad-Integration-ADNW-CAReward-For-iOS) | 2.0.0 | 
| [Tapjoy](RewardVideo-Ad-Integration-ADNW-Tapjoy-For-iOS) | 11.12.2 | 
| [Vungle](RewardVideo-Ad-Integration-ADNW-Vungle-For-iOS) | 6.2.0 | 
| [Nend](RewardVideo-Ad-Integration-ADNW-Nend-For-iOS) | 4.0.6 | 
| [AMoAd](https://github.com/geniee-ssp/RewardVideo-Ads-Integration-ADNW-Amoad-For-iOS) | 5.2.1 | 



## クラスとプロトコル
iOS動画リワード配信には以下のクラスを使用します。
GNSRequest.h
GNSRewardVideoAd.h
GNSRewardVideoAdDelegate.h

## ATS設定
Xcodeプロジェクトの<app name> Info.plistファイルに以下を追加してください：
```
<key>NSAppTransportSecurity</key>
<dict>
  <key>NSAllowsLocalNetworking</key>
  <true/>
  <key>NSAllowsArbitraryLoads</key>
  <true/>
</dict>
```


