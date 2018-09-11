Provision an instance, we recommend Ubuntu 16.04 LTS (Sept 2018)

### DigitalOcean
* Setup an SSH key with DigitalOcean ([docs])(https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)
* [Create](https://cloud.digitalocean.com/droplets/new) -> Droplets
* Distributions, Select Ubuntu 16.04 x64
* Select region and ensure an SSH key is added to the created instance.

SSH to root@your.droplet.ip and run the following on the command line
(_if using the smallest DigitalOcean 1G Droplet use the following first:_)
```
sudo dd if=/dev/zero of=/var/swap.img bs=1024k count=1000
sudo mkswap /var/swap.img
sudo chmod 600 /var/swap.img
sudo swapon /var/swap.img
```

```
apt-get update
apt-get dist-upgrade -y
apt-get install -y build-essential software-properties-common libtool \
autotools-dev pkg-config libssl-dev libboost-all-dev \
libminiupnpc-dev autoconf automake libevent-dev git

add-apt-repository -y ppa:bitcoin/bitcoin \
&& apt-get update \
&& apt-get install -y libdb4.8-dev libdb4.8++-dev

git clone https://github.com/Manbearpixel/Odin.git \
&& cd Odin \
&& git checkout odin-fork \
&& ./autogen.sh \
&& ./configure \
&& make \
&& make install
```
