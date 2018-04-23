# 기본조건
`bitzeny core wallet`이 설치되어 있어야한다. 다음을 참고한다.
https://github.com/cryptozeny/CopyCoinStudy/wiki/Deploy-BitZeny-Insight-Blockexplorer-with-API-on-Ubuntu-16.04-VPS

# bitzenyd 설정
`bitzeny.conf`를 생성한다.
```
$ nano ~/.bitzeny/bitzeny.conf 
```

다음을 입력한다.
```
rpcuser=user
rpcpassword=pass
rpcallowip=127.0.0.1
server=1
```

비트제니 데몬을 실행
```
$ ~/bitzeny/src/bitzenyd
```

cpuminer 다운로드후, 디펜던시 설치후, 빌드
```
$ cd
$ git clone https://github.com/cryptozeny/cpuminer.git
$ sudo apt-get install build-essential libcurl4-openssl-dev
$ cd cpuminer && ./autogen.sh && ./nomacro.pl && ./configure CFLAGS="-O3" && make
```

채굴: 테스트이므로 `1 core`만 사용한다. 모든코어를 사용하려면 `-t *NUMBER*` 옵션을 삭제하거나 숫자를 바꾸면 된다. `--coinbase-addr=` 주소는 각자의 주소를 사용한다.
```
$ ./minerd -a yescrypt -o localhost:9252 -t 1 -u user -p pass --coinbase-addr=Zq5xs4d2T6HCE7GF1qeiaxr2x77JveytBP
```

다음과 같이 나오면 성공이다. 하지만 해시파워가 부족하여 `yay!!!`가 출력되지않고 채굴도 이루어지지 않는다.
```
** cpuminer-mc 2.6.0 by macchky@github **
ZNY donation address: Zq83XMtc9gShkgi4bNNHWA4FDbMe8dFQmD (macchky)

[2018-04-23 18:52:12] 1 miner threads started, using 'yescrypt' algorithm.
[2018-04-23 18:52:12] Long-polling activated for http://localhost:9252
[2018-04-23 18:52:20] thread 0: 4096 hashes, 0.52 khash/s
[2018-04-23 18:53:12] thread 0: 26855 hashes, 0.51 khash/s
```