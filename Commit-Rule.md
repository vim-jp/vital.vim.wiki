## コミットメッセージ
コミットメッセージは以下のルールで書かれるのが推奨される。

モジュールに対するコミットの場合は、`{モジュール名}: ` で始める。
これは、help や spec への変更の場合も同様。

例:

```
Data.String: Remove extra whitespaces
```

vitalizer に対するコミットの場合は、`vitalizer: ` で始める。

例:

```
vitalizer: Add s:echoerr()
```

上記以外のもの(coreの部分や README、モジュールの移動など) については、特に prefix を付けない。