
## 前準備 （最初に本当に1回やればいい）

1. https://docs.microsoft.com/en-us/windows/wsl/install-win10 にある手順で　WSL を有効にする
2. Microsoft Store から Debian をインストールする
3. VS code などで レポジトリ https://github.com/VOCALENDAR/vocalendar-core.git を適当な場所に clone しておく

## 環境のセットアップ

まず最初に WSL の Debian を起動する。初回は Unix 側のユーザ名とパスワードを聞かれるので設定しておく。
起動出来たらansible をインストールする(sudo のパスワードは最初に入力したUnixユーザのもの)。

```
$ sudo apt update
$ sudo apt install ansible
```

その後、clone してあるレポジトリのディレクトリに移動する。もしデスクトップにあるなら以下のような感じ

```
$ cd /mnt/c/Users/windows-user-name/Desktop/vocalendar-core
```

移動後、ansible を動かす。このとき Unix ユーザ側のパスワードを聞かれるので入力すること。

```
$ ansible-playbook wsl.yml
```

最初は物凄く時間がかかるので暫く放っておく。エラーなく終了したら、変更を適用すために bash を再起動する（一度 WSL のウィンドウを開きなおして cd しなおしてもいいけど)。

```
$ exec bash -l
```

あとは基本的に普通の rails の環境。

必要な gem を入れる

```
$ bundle
```

db:migrate

```
$ rake db:migrate
```


## サーバの起動

レポジトリのディレクトリに移動して

```
$ rails s
```
