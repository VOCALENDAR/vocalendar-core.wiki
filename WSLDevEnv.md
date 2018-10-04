## 前準備 （初回に1度だけ行えばよい）

1. [Windows 10 Installation Guide](https://docs.microsoft.com/windows/wsl/install-win10)に従いWSLを有効にする
2. Microsoft Storeから[Debian](https://www.microsoft.com/p/debian-gnu-linux/9msvkqc78pk6)をインストールする
3. [VS code](https://code.visualstudio.com/)などでリポジトリ https://github.com/VOCALENDAR/vocalendar-core.git を適当な場所に clone する

## 環境のセットアップ

### ansibleのセットアップ

まず最初にWSLのDebianを起動する。初回はUnix側のユーザ名とパスワードを聞かれるので適当に設定する。
ログイン出来たらansibleをインストールする(`sudo`のパスワードは最初に入力したUnixユーザのもの)。

```
$ sudo apt update
$ sudo apt install ansible
```

その後、cloneしてあるリポジトリのディレクトリに移動する。もしデスクトップにあるなら以下のようになる。

```
$ cd /mnt/c/Users/windows-user-name/Desktop/vocalendar-core
```

移動後、ansibleを実行する。このときUnixユーザ側のパスワードを聞かれるので入力する。

```
$ ansible-playbook wsl.yml
```

初回は物凄く時間がかかるので暫く放っておく。エラーなく終了したら、変更を適用すためにbashを再起動する（一度WSLのウィンドウを開きなおして`cd`しなおしてもいいけど）。

```
$ exec bash -l
```

あとは基本的に普通のrailsの環境構築となる。

### railsのセットアップ

必要なgemを入れる。

```
$ bundle
```

`db:migrate`を行う。

```
$ rake db:migrate
```

## サーバの起動

リポジトリのディレクトリに移動して`server`を起動。

```
$ rails s
```