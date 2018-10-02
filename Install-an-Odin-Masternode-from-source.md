The following install steps have been tested with Ubuntu 16.04 LTS (Sept 2018)

#### [› Setup headless ODIN-Qt on a VPS](/odinblockchain/wiki/wiki/Staking-ODIN-on-a-VPS)

_If using a VM/VPS with **<1GB** of memory run the following first:_
```
sudo dd if=/dev/zero of=/var/swap.img bs=1024k count=1000
sudo mkswap /var/swap.img
sudo chmod 600 /var/swap.img
sudo swapon /var/swap.img
```

Build odind from source:
```
apt-get update
apt-get dist-upgrade -y
apt-get install -y build-essential software-properties-common libtool \
autotools-dev pkg-config libssl-dev libboost-all-dev \
libminiupnpc-dev autoconf automake libevent-dev git

add-apt-repository -y ppa:bitcoin/bitcoin \
&& apt-get update \
&& apt-get install -y libdb4.8-dev libdb4.8++-dev

git clone https://github.com/odinblockchain/Odin.git \
&& cd Odin \
&& ./autogen.sh \
&& ./configure \
&& make \
&& make install
```
