## マニュアル

- http://manpages.ubuntu.com/manpages/trusty/en/man1/tmux.1.html

## プレフィックスキーの設定

デフォルト `C-b` を `C-q` に変更。

```
unbind-key C-b
set-option -g prefix C-q
```

## コピーモードのキーバインドの設定

vi風にする。

```
set-window-option -g mode-keys vi
```

## コピーモード

コピーモードに入る。

```
<Prefix>-[
```

ペーストする。

```
<Prefix>-[
```

コピーモード中の操作（キーバインドがvi風の場合）

- コピーモードを抜ける : q
- 選択開始 : Space
- 選択部分をコピー : Enter
- 選択解除 : Escape