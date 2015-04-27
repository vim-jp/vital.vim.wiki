## Commit messages

コミットメッセージは以下のルールで書かれるのが推奨される。

モジュールに対するコミットの場合は、`{モジュール名}: ` で始める。
これは、help や test への変更の場合も同様。

Example:

```
Data.String: Remove extra whitespaces
```

vitalizer に対するコミットの場合は、`vitalizer: ` で始める。

Example:

```
vitalizer: Add s:echoerr()
```

上記以外のもの(coreの部分や README、モジュールの移動など) については、特に prefix を付けない。

## Guidelines for committing

- Write a document
- Commit message format
    * see above
- Write a test
    * see [`vital.vim/test/README.md`](https://github.com/vim-jp/vital.vim/blob/master/test/README.md)
- (Write a Changelog)
    * 既存の関数の挙動を変更する場合には [`vital.vim/Changes`](https://github.com/vim-jp/vital.vim/blob/master/Changes) に記述する
    * 記述した情報が `:Vitalize` 実行時に表示される

see http://lingr.com/room/vim/archives/2013/07/13#message-15897233

