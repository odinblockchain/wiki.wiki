Provision an instance, we recommend Ubuntu 16.04 LTS;


Run the following on the command line
```
apt-get update
apt-get dist-upgrade -y
apt-get install -y build-essential software-properties-common libtool \
	autotools-dev pkg-config libssl-dev libboost-all-dev \
	libminiupnpc-dev autoconf automake libevent-dev git

# Extra Repo & packages
RUN add-apt-repository -y ppa:bitcoin/bitcoin \
	&& apt-get update \
	&& apt-get install -y libdb4.8-dev libdb4.8++-dev


# Clone git repo and compile
RUN git clone https://github.com/Manbearpixel/Odin.git \
	&& cd Odin \
	&& git checkout odin-fork \
	&& ./autogen.sh \
	&& ./configure \
	&& make \
	&& make install
```
