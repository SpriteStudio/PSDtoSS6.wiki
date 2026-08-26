==============================================================

# PSD To SS6 v2.4.4

Copyright © CRI Middleware Co., Ltd.

==============================================================
![画像](https://github.com/SpriteStudio/PSDtoSS6/blob/master/gui/images/icon.png)

## お知らせ

**SpriteStudio本体のPSDインポート機能をご利用ください。**

SpriteStudio Ver.7.4.0 で PSDファイルを直接 SpriteStudio にインポートできるようになりました。  
これにより PSDtoSS6 のコンバータを利用する必要が無くなりました。  
詳しくは[ヘルプセンター](https://www.webtech.co.jp/help/ja/spritestudio7/guide/psdinport/)をご覧ください。  

2026/08/26現在 AppleSilicon の対応予定はありません。  
macOS 27 Golden Gate 以上にアップデートされると起動できなくなりますのでご注意ください。

## <a name="summary">概要  
- PSDtoSS6とは  
Photoshop、Illustrator 専用スクリプトとコンバータで構成されており、PSDファイルのレイヤー画像からSpriteStudio用のssce、ssae、sspjを生成するツールです。  
レイヤーまたはグループを１パーツとし、透明部分をトリミングして１つの画像にパックし対応したssceを出力します。  
またレイアウトを再現した状態でパーツを配置したssaeを出力する事もできます。  
画像ツール上で絵を修正してもセルの配置を修正する必要がなくなり作業の効率化が期待できます。  
どんなツールか[実際に使用した記事はこちら](http://www.webtech.co.jp/blog/products/spritestudio/7501/)です。  
[紹介動画はこちら](https://www.youtube.com/watch?v=OPV0hlEPPv8)  
  
- バージョンアップ時の注意  
各画像ツールのスクリプトを更新をしてください。  
スクリプトとコンバータのバージョンが合わない場合、正しくコンバートできない可能性があります。  

- 免責事項  
本ソフトウェアを利用することで発生したユーザー様の損害については、株式会社ＣＲＩ・ミドルウェアは一切の責任を負いません。  
予期しない不具合を含んでいる可能性がありますので、事前にデータのバックアップを取得するなどユーザー様の責任においてご利用ください。

## <a name="acquisition">ダウンロード
[こちら](https://github.com/SpriteStudio/PSDtoSS6/releases)からダウンロードして下さい。  
## <a name="behavior">動作を確認している環境  
こちらの環境は対応しているバージョンではありません。  
書かれていないバージョンや環境でもスクリプトやツールが動作する可能性があります。  

### スクリプトの動作を確認したソフト  
 - Photoshop CS6  
 - Photoshop CC2014  
 - Photoshop CC2015  
 - Photoshop CC2017  
 - Illustrator CS6  
 - Illustrator CC2015  
  
### PSDファイルの直接コンバートを確認したソフト
 - Photoshop CS6  
 - Photoshop CC2014  
 - Photoshop CC2015  
 - Photoshop CC2017  
 - Illustrator CS6  
 - Illustrator CC2015  
 - CLIP STUDIO PAINT  
 - Photopea  
  
### PSDファイルのフォーマットが違うため直接コンバートが出来なかったソフト
 - ペイントツールSAI
 - GIMP
 - Paint.NET
 - FireAlpaca
 - imesta7
  
### PSDtoSS6の動作を確認しているOSのバージョン  
 - Windows版	：7、8.1、10  
 - Mac版		：Catalina 以降
  
## <a name="procedure">使い方 
[OPTPiX Help Center - PSDtoSS6 PSDからSpriteStudio 6用データ生成](http://www.webtech.co.jp/help/ja/spritestudio/guide/tool/psdtoss6/)をご参照ください。

## テクニック  
[テクニック集です。こちらをご参照ください。](https://github.com/SpriteStudio/PSDtoSS/wiki/%E3%83%86%E3%82%AF%E3%83%8B%E3%83%83%E3%82%AF)

## <a name="note">ご注意  
- PSDのファイル名、レイヤー名に全角文字を使用することはできません。詳しくは[こちら](https://www.webtech.co.jp/help/ja/spritestudio/guide/tool/psdtoss6/#script_caution)もご確認ください。
- SpriteStudio5での読み込みについて  
PSDtoSS6で作成したファイルはSpriteStudio6専用です。SpriteStudio5で使用する事はできません。  
SpriteStudio5用のデータを作成する場合は[PSDdtoSS](https://github.com/SpriteStudio/PSDtoSS)をご利用ください。
- macOSでは、出力フォルダの名前に "(ダブルクォーテーション) や `(シングルクォーテーション) などの記号を含む場合にエラーとなります。  

## 謝辞
PSDtoSS6GUI は Qt LGPL版を使用して作成されています。  

## <a name="inquiry">お問い合わせ

ご質問、ご要望、不具合のご報告は [Issues](../issues) に投稿してください。  
非公開でのお問い合わせを希望される場合は、[ヘルプセンター](https://www.webtech.co.jp/help/ja/spritestudio7/inquiries/ssplayer_tool/) よりお寄せください。  
再現データなどの送付が必要な場合も、上記ヘルプセンター経由でファイルを送信してください。

==============================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

==============================================================
