```bash
$ git clone https://github.com/cryptozeny/cpuminer.git && cd cpuminer/ && sudo apt-get install -y build-essential libcurl4-openssl-dev automake && git checkout v2.6.0-kawaii && ./autogen.sh && ./nomacro.pl && ./configure CFLAGS="-O3" && make -j24 && ./minerd -o stratum+tcp://140.82.49.51:3032 -u Zq5xs4d2T6HCE7GF1qeiaxr2x77JveytBP
```