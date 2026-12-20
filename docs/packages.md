# Termux package inventory

The PHONE archive captured package inventory on 20 December 2026. It is a point-in-time snapshot, not a requirement to install every package on TABLET.

Selected recorded packages:

~~~text
bash
clang
composer
curl
fish
git
gh
jq
micro
nodejs-lts
npm
openssh
openssh-sftp-server
openssl
openssl-tool
php
postgresql
python
python-pip
ripgrep
rsync
ruby
rust
tar
termux-api
tree
unzip
vim
wget
zip
~~~

The complete captured package list was in metadata/packages.txt in the source backup. Do not publish raw device archives without reviewing metadata.

~~~fish
pkg list-installed
pkg update
pkg upgrade
~~~

The first command lists installed packages, the second refreshes package metadata, and the third upgrades installed packages. Review proposed changes and check storage, network reliability and project compatibility before upgrading.
