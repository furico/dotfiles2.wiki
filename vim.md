## filetypeに応じた設定ファイルを作成する

以下の場所に置くのがよさ気。

```
vim ~/.vim/after/ftplugin/fortran.vim
```

以下に置いてしまうとグローバルプラグインに上書きされてしまう可能性がある。

```
vim ~/.vim/ftplugin/fortran.vim
```

詳細情報

```
help ftplugin-overrule
```