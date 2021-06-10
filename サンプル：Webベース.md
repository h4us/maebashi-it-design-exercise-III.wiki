# A-frame / AR.js 

## AR.js

### デフォルトのマーカー

[CodeSandboxリンク](https://codesandbox.io/s/arjs-getting-started-t3ye0?file=/index.html)
 / [ブラウザプレビュー](https://t3ye0.csb.app/)

- 使用されているマーカーは[ここ](https://raw.githubusercontent.com/AR-js-org/AR.js/master/data/images/hiro.png)にあります。

### バーコード式の複数のマーカーに異なるモデルを設定する

[CodeSandboxリンク](https://codesandbox.io/s/arjs-getting-started-t3ye0?file=/multi-marker.html) / [ブラウザプレビュー](https://t3ye0.csb.app/multi-marker.html)

- ２次元バーコードをマーカーとして使用することで、複数のモデルデータを割り振ることができます。
- 使用可能なバーコードは[ここ](https://github.com/nicolocarpignoli/artoolkit-barcode-markers-collection)にあります。もしくは[オンラインのジェネレーター](https://au.gmented.com/app/marker/marker.php)で必要な分を生成してダウンロードすることもできます。

### 特定の画像をマーカーのように扱う（NFT / 画像トラッキング）

[CodeSandboxリンク](https://codesandbox.io/s/arjs-getting-started-t3ye0?file=/image-based.html) / [ブラウザプレビュー](https://t3ye0.csb.app/image-based.html)

- あらかじめ画像から生成したメタデータを読み込んでおくことで、普通の画像をマーカーのように利用できます。
- メタデータの生成には[NFT-Marker-Creator](https://github.com/Carnaux/NFT-Marker-Creator)などが利用できます。これのオンライン版が https://carnaux.github.io/NFT-Marker-Creator/ から利用できますが、若干挙動が不安定なので、自分のコンピューターにセットアップして生成するほうが無難かもしれません...

# model-viewer

### Android / iOS のOSに組み込まれているAR機能を利用したビューワーのサンプル

[CodeSandboxリンク](https://codesandbox.io/s/model-viewer-getting-started-ok2tm) / [ブラウザプレビュー](https://ok2tm.sse.codesandbox.io/)

- Androidユーザーは使用しているAndroidのバージョンによっては追加コンポーネント（アプリケーション）のインストールが必要。