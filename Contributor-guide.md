## 日本語翻訳への貢献

Playdocja (https://github.com/garbagetown/playdocja) 上で翻訳を進めています。

### 翻訳の流れ

未翻訳のドキュメントを翻訳する場合、ForkしてPullReqestを送ってください。
（githubでweb上からドキュメントを編集すると自動的にFork -> PullReqestの流れになります。非常に手軽に翻訳に貢献することが可能です。）
翻訳チームでコミットさせて頂きます。

### 翻訳の流れ(コミッター)

1. 翻訳されていないページを github の issue に追加する
2. ページを翻訳したいメンバーはそのページの issue を自分にアサインする
3. 翻訳して github に push する
4. issue にレビュー依頼をする
5. 別のメンバーがレビューをして、問題が無ければ issue をクローズする


### 翻訳規則

#### 原文はコメントアウトして残す

<span class="deco" style="font-style:italic;"><span class="deco" style="font-weight:bold;">
原文</span></span>

    # Play 2.0 current status

    Play 2.0 beta is a preview of the next major version of Play framework, which integrates a brand new build system and awesome asynchronous architecture all with native Java and Scala support.


<span class="deco" style="font-style:italic;"><span class="deco" style="font-weight:bold;">
翻訳</span></span>

    <!--
    # Play 2.0 current status
    -->

    # Play 2.0 の現在のステータス

    <!--
    Play 2.0 beta is a preview of the next major version of Play framework, which integrates a brand new build system and awesome asynchronous architecture all with native Java and Scala support.
    -->
    Play2.0 beta は Play framework の次のメジャーバージョンのプレビュー版です。
    新しいビルドシステムと非同期アーキテクチャをJava,Scalaに統合します。


## 英語版ドキュメントの誤り、不備について

英語版ドキュメントの誤りや不備を発見した場合は、原則として以下の手順に従って対応してください。

1. [オリジナルの wiki](https://github.com/playframework/Play20/wiki) を確認し、発見した誤りまたは不備が依然として修正されていないことを確認する
2. オリジナルの wiki を編集する
3. Playframework の次のリリースで当該修正が取り込まれていることを確認する
4. 修正が取り込まれたバージョンのドキュメントを翻訳する

状況に応じて上記手順が多少前後しても問題ないと考えますが、日本語版ドキュメントのみが改善され、英語版ドキュメントにフィードバックされない状況は避けてください。