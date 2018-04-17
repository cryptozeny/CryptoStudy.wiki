WOWNERO build on ubuntu 16.04

https://github.com/wownero/wownero

# 디펜던시
`$ sudo apt-get install build-essential cmake pkg-config libboost-all-dev libssl-dev libzmq3-dev libunbound-dev libsodium-dev libminiupnpc-dev libunwind8-dev liblzma-dev libreadline6-dev libldns-dev libexpat1-dev libgtest-dev doxygen graphviz `

# 클론
`$ git clone --recursive https://github.com/wownero/wownero.git`  
`$ cd wownero && git submodule init && git submodule update`  

# 빌드
`$ make`
