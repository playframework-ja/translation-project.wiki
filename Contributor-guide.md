# 翻訳の流れ

## コミット権限がない場合

未翻訳のドキュメントを翻訳する場合、fork して Pull Reqest を送ってください。
（github で web 上からドキュメントを編集すると自動的に fork -> Pull Reqest が実行されるので、手軽に翻訳に貢献頂けます！）
お送り頂いた Pull Request は、翻訳チームで確認してコミットします。

## コミット権限がある場合

1. 翻訳されていないページを github の issue に追加する
2. ページを翻訳したいメンバーはそのページの issue を自分にアサインする
3. 翻訳して github に push する
4. 第三者のレビュは必要ない場合
    1. 自分で issue をクローズする
5. 第三者のレビュが必要な場合
    1. issue コメントに `@` でレビュアを指定してレビュを依頼する
    2. レビュアは翻訳の内容を確認して、レビュ結果に応じて下記いずれかの対応を行う
        * 指摘が無い場合は issue をクローズする
        * 指摘事項が少ない、または具体的な場合は issue コメントに指摘事項をコメントする
        * 指摘事項が多い、または説明し辛い場合は "fix_#999" のようなブランチを作成し、指摘事項を反映し、pullrequest を送る
    3. レビュアから指摘があった場合、レビュ依頼者は上記 3.～5. をくり返す
6. 既にクローズされている issue であっても、修正の必要がある場合は、適宜 "fix_#999" のようなブランチを作成して修正しし、pullrequest を送る


# 翻訳規則

## 原文のコメントアウト

原文を一行ずつコメントアウトして、その次の行に翻訳文を追記してください。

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

原則として安易な意訳、訳註は行わず、英語版ドキュメントを忠実に翻訳してください。

英語版ドキュメントを改善することで翻訳版が読み易くなる場合は、英語版ドキュメントの誤りを発見した場合と同様、まず英語版ドキュメントを改善し、それから翻訳版に反映してください。

英語版ドキュメントに改善の余地はなく、意訳または訳註を行うことで翻訳版の可読性が著しく向上する場合にのみ、意訳または訳註を行い、コミットコメントにその旨を追記してください。