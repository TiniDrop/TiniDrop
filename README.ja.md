# TiniDrop

[English](README.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · **日本語**

資金調達や取引のためのデータルームと追跡リンク。

TiniDropは、ドイツ・ヴュルツブルク発の、ピッチとデータルームのためのホスティング型プロダクトです。創業者はピッチデッキ、提案書、デューデリジェンス用フォルダを送り、誰が開いたか、どのページを読んだか、署名したかを確認できます。ページ別分析、署名、NDA、投資家向けリンクが1つのアカウントにまとまっています。ピッチをPDFではなくページにしたいときは、同じアカウントでHTMLやZIPをホストできます。

**[tinidrop.com](https://tinidrop.com)** · ドイツ・ヴュルツブルク · 英語、スペイン語、ポルトガル語、ドイツ語、フランス語、アラビア語、日本語

<p align="center">
  <img src="assets/homepage.png" alt="TiniDropのホームページ" width="820" />
</p>

## データルーム

データルームはProから利用でき、3ルームまで使えます。Pro Maxではルーム数無制限とファイル単位の権限が加わり、フォルダ、書面でのQ&A、監査ログ、取引タスクも使えます。このルームは、シードからシリーズAまでのデューデリジェンス向けで、公開価格で、ピッチデッキを送ったのと同じアカウントから使えます。Pro Maxには14日間の無料トライアルがあります。

## 追跡できる投資家向けリンク

PDF、ピッチデッキ、提案書、契約書はブラウザで開きます。受け取った人はファイルをダウンロードする必要も、アカウントを作成する必要もありません。閲覧数はFreeで確認できます。有料プランでは、誰がいつリンクを開いたかがわかり、相手が再び訪れたときにメールが届きます。Proでは各ページの閲覧時間もわかります。

<p align="center">
  <img src="assets/scene-link.png" alt="共有リンクをコピーする" width="520" />
</p>

## 署名とロック

Soloでは、ファイルを開く前に署名を必須にできます。Proでは複数当事者の署名と、閲覧者がファイルを開く前に同意するNDAが加わります。パスワード、閲覧専用、透かし、メール取得、スクリーンショット防止を同じリンクに設定できます。

<p align="center">
  <img src="assets/scene-pdf.png" alt="ブラウザでドキュメントを読む" width="520" />
</p>

## ピッチページ

フォルダ内のファイルはまとめてアップロードできます。HTMLや、`index.html`を含むZIPは、`*.tinidrop.app`上の公開サイトになります。独自ドメインは、ウェブサイトならStarterから、ドキュメントならProから使えます。静的ビルドはそのままホストされたデモになります。HTTPS対応で、GitもCIも不要です。

<p align="center">
  <img src="assets/scene-upload.png" alt="デスクからファイルをアップロードする" width="520" />
</p>

Solo以上ではAPI、Webhook、ファイルリクエストリンクも使えるため、相手はアカウントなしでファイルを送り返せます。[CLI](https://github.com/TiniDrop/cli)と[APIドキュメント](https://tinidrop.com/api-docs)もあります。

## 料金

現在の製品の月額料金です。年額払いはサイトでご確認ください。Freeにカードは不要です。ファイルはEUに保存されます。

| プラン | 料金 | 内容 |
| --- | --- | --- |
| **Free** | $0 | 1ファイルあたり5 MB、ファイル1件 + ウェブサイト1件、30日間のリンク、QR、閲覧数、ブラウザ内のPDF/HTML |
| **Starter** | $7 | 無期限リンク、TiniDropブランディングなし、25 MB、閲覧者の確認、メール通知、ウェブサイト用の独自ドメイン |
| **Solo** | $15 | パスワード、ダウンロード無効化、eSign必須、カスタムURLスラッグ、API、Webhook、ファイルリクエスト、75 MB |
| **Pro** | $35 | データルーム（3）、ページ別分析、NDA、透かし、複数当事者のeSign、ドキュメント用の独自ドメイン、チーム5席 |
| **Pro Max** | $99 | データルーム無制限、ファイル単位の権限、監査ログ、Q&A、スクリーンショット防止、チーム10席、14日間の無料トライアル |

[全プランの比較](https://tinidrop.com/pricing)

## 公開リポジトリ

製品本体は非公開です。公開しているのは以下です。

| リポジトリ | |
| --- | --- |
| [TiniDrop](https://github.com/TiniDrop/TiniDrop) | このプロフィール |
| [cli](https://github.com/TiniDrop/cli) | `tinidrop deploy ./dist` |
| [brand](https://github.com/TiniDrop/brand) | ロゴとカラー |
| [templates](https://github.com/TiniDrop/templates) | ZIPにしてホストできるHTML |
| [examples](https://github.com/TiniDrop/examples) | Sweet DelightsのサイトとNDAのサンプル |
| [security](https://github.com/TiniDrop/security) | 脆弱性の報告方法 |

## お問い合わせ

[hello@tinidrop.com](mailto:hello@tinidrop.com) · [tinidrop.com](https://tinidrop.com) · [API](https://tinidrop.com/api-docs) · [LinkedIn](https://linkedin.com/company/tinidrop) · [X](https://x.com/tinidrophq) · [Instagram](https://www.instagram.com/tinidrop/) · [Facebook](https://www.facebook.com/p/TiniDrop-61590698865356/)
