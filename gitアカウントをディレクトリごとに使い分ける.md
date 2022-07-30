##### 適当な名前の設定ファイル（~/.gitconfig_privateとか）を作成する
```
[user]
        name = xxxx
        email = xxx@xxx
```


##### ディレクトリ指定でgitconfigに読み込ませる
```
[includeIf "gitdir:~/Private/"]
        path = ~/.gitconfig_private
```

