## zsh

http://uchuzsh.connpass.com/event/13809/presentation/

### エイリアス

例：

```
alias ls='ls -F'
alias ll='ls -l'
```

`ll`内の`ls`は展開されて、最終的に`ll`は`ls -F -l`と同じになる。

定義されているエイリアスを確認

```
alias # エイリアス一覧
alias {WORD} # {WORD}に登録されているエイリアスを表示
```

エイリアス定義の削除

```
unalias {WORD}
```