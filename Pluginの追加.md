#### PolymorphicAds Unity SDKの追加

##### 以下のファイルをダウンロードします

* [PolymorphicAdsUnitySDK.unitypackage](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-unity)


#### SDKをインストールする

Unityを開き、プロジェクトが表示された状態で、ダウンロードしたPolymorphicAdsUnitySDK.unitypackageファイルをダブルクリックし、PolymorphicAds Unity SDKをアプリケーションに追加します。

---

#### UnityプロジェクトにSDKを追加する
* Unity のメニューより GameObject を選択 > Create Empty
* Pluginsフォルダ内のFSAdNetworkスクリプトをGameObjectにセットする
* GameObjectの名前を`FSAdNetwork`に変更する

---

#### xcodeでの設定方法

xcodeプロジェクトをビルドで出力した後に、下記のリンクを参考に設定してください。

* [フレームワーク利用時の共通設定](https://github.com/FullSpeedInc-SmartPhoneDepartment/PolymorphicAds-ad-ios/wiki/%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%83%AF%E3%83%BC%E3%82%AF%E5%88%A9%E7%94%A8%E6%99%82%E3%81%AE%E5%85%B1%E9%80%9A%E8%A8%AD%E5%AE%9A)

---

#### インポート後に、次のようなエラーが表示されることがあります:

```java
Could not create texture from Assets/Plugins/iOS/FSAdNetwork-Resources.bundle/offline_twinpanel@2x.png: File could not be read
```

Unity コンソールに表示されます。SDKをインポート時のみ発生し、安全に消去できます（「Clear」ボタンはUnity コンソール左上にあります）。インポート処理中に一時的に発生するだけで、このエラーがビルドまたはパブリッシュに影響を及ぼすことはありません！