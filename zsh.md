## 参考

- http://zsh.sourceforge.net/Doc/Release/index.html
- https://github.com/mollifier/uchuzsh
- http://uchuzsh.connpass.com/event/13809/presentation/

## コマンドライン履歴の活用

grepで全件から検索

`alias ha='history -n 1 | grep'` に設定した。

```
ha PATTERN
```

インクリメンタル検索（ `^*` が使える）

```
^R  PATTERN
```

今の入力を元に履歴から補完

```
入力中に ^O（オー）
```

### 組み込みコマンド

- alias
- autoload
- setopt

### 補完機能

補完機能を有効にする。（Ubuntuではデフォルトで有効になってた）

```
autoload -Uz compinit
compinit
```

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

### グローバルエイリアス

引数部分にも適用されるエイリアス。`-g`オプションを付ける。

例：

```
alias -g L='| less'
```

次のように展開される。

```
cat {FILE} L # => cat {FILE} | less
```