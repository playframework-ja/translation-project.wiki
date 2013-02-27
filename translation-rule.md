翻訳を行う場合は、以下の内容をご確認ください。

## 原文のコメントアウト

原文を一行ずつコメントアウトして、その次の行に翻訳文を追記してください。

複数行を一気にコメントアウトすると翻訳漏れが起こりやすくなるので、面倒でも一行ずつコメントアウトしてください。

原文

    # Play 2.0 current status

    Play 2.0 beta is a preview of the next major version of Play framework, which integrates a brand new build system and awesome asynchronous architecture all with native Java and Scala support.


翻訳

    <!--
    # Play 2.0 current status
    -->
    # Play 2.0 の現在のステータス

    <!--
    Play 2.0 beta is a preview of the next major version of Play framework, which integrates a brand new build system and awesome asynchronous architecture all with native Java and Scala support.
    -->
    Play2.0 beta は Play framework の次のメジャーバージョンのプレビュー版です。新しいビルドシステムと非同期アーキテクチャをJava,Scalaに統合します。


## 訳語の統一

訳語に迷った場合は [訳語辞書](https://github.com/garbagetown/playdocja/wiki/dictionary) を参照してください。

訳語辞書に探している単語が見つからない場合は自由に翻訳し、訳語辞書に追記してください。


## 全角文字と半角文字

可読性向上のため、全角文字と半角文字の間に半角スペースをひとつ挿入してください。

英数字と記号は原則として半角で記述してください。カタカナは全角で記述してください。


## 翻訳完了コメント

翻訳が完了したら、先頭行に特別なコメント `<!-- translated -->` を挿入してください。

playdocja アプリケーションは、このコメントの有無で翻訳が完了しているかどうかを判断し、そのページへのリンク色を制御しています。


## 英語版ドキュメントの誤りについて

英語版ドキュメントの誤りを発見した場合は、原則として以下の手順に従って対応してください。

1. [オリジナルの wiki](https://github.com/playframework/Play20/wiki) を確認し、発見した誤りが修正されていないことを確認する
2. オリジナルの wiki を編集する
3. Playframework の次のリリースで当該修正が取り込まれていることを確認する
4. 修正が取り込まれたバージョンのドキュメントを翻訳する

状況に応じて上記の手順が多少前後しても問題ありませんが、日本語版ドキュメントのみが改善され、英語版ドキュメントにフィードバックされない状況は避けてください。


## 意訳、訳註について

原則として、英語版ドキュメントに忠実に翻訳してください。「この単語は一般的でないから括弧書きで説明を付け加えたいな」「このプロダクトには有用なサイトがあるのでリンクを紹介してあげたいな」と思うことがあっても、英語版ドキュメントに存在しない情報は付け加えないでください。

英語版ドキュメントを改善することで翻訳版が読み易くなる場合は、英語版ドキュメントの誤りを発見した場合と同様、まず英語版ドキュメントを改善し、それから翻訳版に反映してください。

英語版ドキュメントに改善の余地はなく、意訳または訳註を行うことで翻訳版の可読性が著しく向上する場合にのみ、意訳または訳註を行い、コミットコメントにその旨を追記してください。