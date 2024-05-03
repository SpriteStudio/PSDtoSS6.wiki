==============================================================

# PSD To SS6 v2.4.4

Copyright © CRI Middleware Co., Ltd.

==============================================================
![画像](https://github.com/SpriteStudio/PSDtoSS6/blob/master/gui/images/icon.png)
## <a name="summary">概要  
- PSDtoSS6とは  
Photoshop、Illustratorのスクリプトとコンバータを使用しPSDファイル等のレイヤー画像からSpriteStudio6用のssce、ssae、sspjを作成するコンバータです。  
レイヤーまたはグループを１パーツとし、透明部分をトリミングして１つの画像にパックし対応したssceを出力します。  
またレイアウトを再現した状態でパーツを配置したssaeを出力する事もできます。  
画像ツール上で絵を修正してもセルの配置を修正する必要がなくなり作業の効率化が期待できます。  
どんなツールか[実際に使用した記事はこちら](http://www.webtech.co.jp/blog/products/spritestudio/7501/)です。  
[紹介動画はこちら](https://www.youtube.com/watch?v=OPV0hlEPPv8)  
  
- バージョンアップ時の注意  
各画像ツールのスクリプトを更新をしてください。  
スクリプトとコンバータのバージョンが合わない場合、正しくコンバートできない可能性があります。  

- 免責事項  
本ソフトウェアを利用することで発生したユーザー様の損害については、ウェブテクノロジは一切の責任を負いません。  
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

### <a href="https://github.com/SpriteStudio/PSDtoSS6/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/PSDtoSS6/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/PSDtoSS6/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/PSDtoSS6/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/PSDtoSS6/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[PSDtoSS6]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

==============================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

==============================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。