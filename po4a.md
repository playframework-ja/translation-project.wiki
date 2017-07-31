po4a
=====

po4a で翻訳作業を機械化する。以下、virtualbox 上の trusty における作業メモ。


```sh
# garbagetown @ garbagetown in ~/Desktop/trusty [5:45:54] 
$ cat Vagrantfile 
# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # The most common configuration options are documented and commented below.
  # For a complete reference, please see the online documentation at
  # https://docs.vagrantup.com.

  # Every Vagrant development environment requires a box. You can search for
  # boxes at https://vagrantcloud.com/search.
  config.vm.box = "ubuntu/trusty64"
(snip)

# garbagetown @ garbagetown in ~/Desktop/trusty [5:45:58] 
$ vagrant up
(snip)
# garbagetown @ garbagetown in ~/Desktop/trusty [5:51:44] 
$ vagrant ssh
Welcome to Ubuntu 14.04.5 LTS (GNU/Linux 3.13.0-125-generic x86_64)
(snip)
```

git がないのでインストールする。
```sh
vagrant@vagrant-ubuntu-trusty-64:~$ which git

vagrant@vagrant-ubuntu-trusty-64:~$ sudo apt-get install git
(snip)
vagrant@vagrant-ubuntu-trusty-64:~$ which git
/usr/bin/git
```

po4a も apt-get でインストールできる。
```sh
vagrant@vagrant-ubuntu-trusty-64:~$ apt-cache search po4a
po4a - tools for helping translation of documentation
dl10n - Debian infrastructure and tools for localization
sisu - documents - structuring, publishing in multiple formats and search

vagrant@vagrant-ubuntu-trusty-64:~$ sudo apt-get install po4a
(snip)
vagrant@vagrant-ubuntu-trusty-64:~$ which po4a
/usr/bin/po4a
```

play のドキュメントだけ clone する。
```sh
vagrant@vagrant-ubuntu-trusty-64:~$ cd /vagrant/

vagrant@vagrant-ubuntu-trusty-64:/vagrant$ git clone https://github.com/playframework/playframework.git
(snip)
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ cd playframework/
vagrant@vagrant-ubuntu-trusty-64:/vagrant/playframework$ git config core.sparsecheckout true
vagrant@vagrant-ubuntu-trusty-64:/vagrant/playframework$ touch .git/info/sparse-checkout
vagrant@vagrant-ubuntu-trusty-64:/vagrant/playframework$ echo documentation/manual/ > .git/info/sparse-checkout
vagrant@vagrant-ubuntu-trusty-64:/vagrant/playframework$ git read-tree -m -u HEAD
```

以下のようなディレクトリ構成とする。
```
./playframework
./playframework/documentation
./playframework/documentation/manual
./translation-project
./translation-project/documentation
./translation-project/documentation/manual
./translation-project/po
./translation-project/po/manual
```

翻訳用ディレクトリを作成する。
- ここでは translation-project ディレクトリを mkdir しているが、本来は playframework-ja から clone する。
- **TODO** translation-project には `documentation` ディレクトリは不要だった...

```sh 
vagrant@vagrant-ubuntu-trusty-64:/vagrant/playframework$ cd ..

vagrant@vagrant-ubuntu-trusty-64:/vagrant$ mkdir translation-project

vagrant@vagrant-ubuntu-trusty-64:/vagrant$ find playframework/documentation/manual/ -type d | sed "s/playframework\///g" | xargs -i mkdir -p translation-project/{}

vagrant@vagrant-ubuntu-trusty-64:/vagrant$ find playframework/documentation/manual/ -type d | sed "s/playframework\/documentation\///g" | xargs -i mkdir -p translation-project/po/{}
```

.po ファイルを作る。
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ find playframework/documentation/ -name "*.md" | sed "s/playframework\/documentation\///g" | xargs -i po4a-updatepo -f text -o markdown -M UTF-8 -m playframework/documentation/{} -p translation-project/po/{}_ja.po
```

本来はここで翻訳作業を行う。
- 旧バージョンの翻訳から .po をリバースして新バージョンの .po にマージしたい。
- 原文のコメントアウトが残っているため po4a-gettextize でリバースできない...
  - **TODO** コメントアウトを除去するスクリプトを噛ませば何とかなりそう

.po ファイルから翻訳文を作成する。デフォルトで 80% 以上翻訳していないとエラーになるので `-k 0` で強制的に出力。
```sh
vagrant@vagrant-ubuntu-trusty-64:/vagrant$ find playframework/documentation/ -name "*.md" | sed "s/playframework\/documentation\///g" | xargs -i po4a-translate -f text -o markdown -M UTF-8 -k 0 -m playframework/documentation/{} -p translation-project/po/{}_ja.po -l translation-project/documentation/{}
```

- **TODO** index.toc もコピーする必要がある