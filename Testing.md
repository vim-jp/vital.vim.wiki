# 以下の議論はthemis導入前のものです


# ことの始まり
 * issue #13 spec がイケてないのをなんとかしたい https://github.com/vim-jp/vital.vim/issues/13
 * 「specがいけてない」とは？
   * そもそもtestの種類は？
   * そもそも何がしたいのか？
   * 何をどう提供するのか？
 * これいいとかすきとか間違っているとかありましたら追記・修正お願いします。

# そもそもにtestの種類は？
## bgnoriの知っている範囲で
 * pythonのdoctest的なもの
   * 目的
     * 動くサンプル
     * 説明のためのコード片
     * ドキュメントに埋め込まれたコードが実装と矛盾しないことを保証する
     * 何を作ろうとしているのか明確化するためのAPI試行錯誤
   * 対象はモジュールとかライブラリとか文章化を必要とするinterface
   * 他の言語での例
     * 本家 http://docs.python.org/3.3/library/doctest.html
     * Haskell でのdoctest https://github.com/sol/doctest-haskell
     * document側での例 http://sphinx-users.jp/doc10/ext/doctest.html
 * unittest / spec系
   * そこそこ厳格に仕様を表現
   * 対象はモジュールとかライブラリとか
   * CIとかで回す
 * 結合テスト (セレニウムとか?よく知らない)
   * 対象はアプリケーション
   * CI
   * あとはbug report採取したしたエラーを発生させる操作パターン

# vital.vimのtestはなにを提供したいのか
 * vitalで作ろうとしているモノの共有、コミュニケーション(document、試行錯誤)
 * vitalのテスト(unittest/spec系）
 * bug reportへの対応

# どう提供するのか？
 * T.B.D. 

# こうあってほしい（未整理)
 * vital的に公式なやりかたは、対象につき１つであってほしい
   * 複数の方式をユーザに読ませるのはどうかと思う。
 * testを表現したfileをvimで開いているときにquickrunで実行できること
 * doctestちっくなものはほしい。いきなりspecはつらい。
 * unittest/spec系もほしい。APIが決まったら網羅的に書きたいものもある
   * TAP(Test Anything Protocol)はどうなんだろう？使ったことないからわからない。
 * 何かライブラリを書く人が、vital.vimのtestモジュールを使えるように
   * vital自身がvitalの提供するtest moduleでテストされている構造
   * dataとかwebとかと同じレベルにtesting.vimとかがあるようにする。
 * documentへのコード埋め込み、もしくはコードへのdocument埋め込み
   * single sourceで両方書くことができる（canであってmustではない）とか
   * vimの:helpとかどうなっているのかしらないのでおかしいことを言っているかもしれない。

