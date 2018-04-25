# NOMP 비트제니 마이닝풀 만들기

## 하드웨어 요구사항
* 2 CPU
* 4096 MB RAM
* 50 GB SSD

## 소프트웨어 요구사항
* BitZeny `z2.0.x` 이상

  https://github.com/BitzenyCoreDevelopers/bitzeny

* Node.js `v7` 이상 : `v8.11.1 LTS` 버젼을 추천한다.

  https://github.com/creationix/nvm

* Redis key-value store `v2.6` 이상 : `Latest` 버젼을 추천한다.

  https://redis.io/topics/quickstart

## VPS 구축
https://github.com/cryptozeny/CopyCoinStudy/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4-Ubuntu-16.04-VPS-%EC%84%A4%EC%B9%98

## 가상화폐 개발환경 구축
https://github.com/cryptozeny/CopyCoinStudy/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4-Ubuntu-16.04-%EA%B0%80%EC%83%81%ED%99%94%ED%8F%90-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%A4%EC%B9%98

## 비트제니 설치
비트제니 다운로드 및 컴파일: `~/bitzeny` 폴더에 설치된다.

> $ sudo add-apt-repository ppa:bitcoin/bitcoin -y && sudo apt-get update -y && sudo apt-get install -y software-properties-common libdb4.8-dev libdb4.8++-dev build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils libboost-all-dev libminiupnpc-dev libzmq3-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev && cd && git clone https://github.com/BitzenyCoreDevelopers/bitzeny.git && cd bitzeny/ && git checkout z2.0.x && ./autogen.sh && ./configure && make

## 비트제니 싱크
싱크는 자동으로 이루어지지만 `약 3일` 정도 걸린다. 하지만 만약 이미 싱크된 비트제니 노드가 있다면, 다음의 방법으로 `약 5분` 내외에 가능하다.

미리 싱크된 비트제니 노드에서 복사하기
https://github.com/cryptozeny/CopyCoinStudy/wiki/%EB%B8%94%EB%A1%9D%EC%B2%B4%EC%9D%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-local-to-remote-host

먼저 `bitzenyd`를 실행시켜 `~/.bitzeny` 폴더 및 환경설정을 만든후, `30초` 뒤에 자동으로 강제종료시킨다.
```ssh
$ ~/bitzeny/src/bitzenyd -daemon && sleep 30 && killall bitzenyd
```

`~/.bitzeny` 폴더를 확인해 본다.
```ssh
$ l ~/.bitzeny/
banlist.dat  chainstate/  debug.log          hashes/      peers.dat
blocks/      db.log       fee_estimates.dat  mempool.dat  wallet.dat
```

원래 있던 `blocks` 및 `chainstate` 폴더를 삭제.
```ssh
$ rm -r ~/.bitzeny/blocks/ && rm -r ~/.bitzeny/chainstate/
```

`ANOTHER COMPUTER`에서 `SERVER(123.123.123.123)` (사용자명 `HARUKA`)로 `RSYNC`를 이용한 복사. `~/.bitzeny` 내부의 `blocks` 및 `chainstate` 폴더를 전송한다. `약 5분` 소요된다.
```ssh
$ rsync -avzu -e 'ssh' ~/.bitzeny/blocks/ HARUKA@123.123.123.123:~/.bitzeny/blocks/
$ rsync -avzu -e 'ssh' ~/.bitzeny/chainstate/ HARUKA@123.123.123.123:~/.bitzeny/chainstate/
```

다시 비트제니를 실행하고, 로그를 확인한다.
```ssh
$ ~/bitzeny/src/bitzenyd -daemon
$ tail -f ~/.bitzeny/debug.log
```

`WARN` 다음과 같은 메세지가 나오면서 시간이 `약 30분` 정도 소요된다. 다운받은 블록데이터를 검증하는 과정이다. `Ctrl+C`로 종료되지 않는다. 기다리는 방법밖에 없다. 도저히 안되겠으면 `killall -9 bitzenyd`로 종료할수는 있지만 추천하지 않는다. 이럴경우 블록체인 데이터가 망가져 다시 다운로드 받아야 할수도 있다.
```
init message: Loading block index from disk...
```

기다리면 싱크가 완료될것이다. 다음으로 확인가능. `progress=1.000000` 이면 완료된것이다.
```
$ tail ~/.bitzeny/debug.log | grep progress=1
2018-04-25 19:38:49 UpdateTip: new best=000000007ac94bdb2345dc8f28795dc55039e01ff41dca33a741674bf783693a height=1204110 version=0x20000000 log2_work=48.424603 tx=2355252 date='2018-04-25 19:38:15' progress=1.000000 cache=385.3MiB(2603143txo)
```

## 비트제니 설정
비트제니 `~/.bitzeny/bitzeny.conf` 설정파일을 만든다
```
$ nano ~/.bitzeny/bitzeny.conf
```

다음을 입력
```
server=1
rpcuser=username 
rpcpassword=password 
rpcport=9252
```

비트제니 종료후, 3초 딜레이후, 재시작
```
$ killall bitzenyd && sleep 3 && ~/bitzeny/src/bitzenyd -daemon
```

## Node.js 설치
https://github.com/cryptozeny/CopyCoinStudy/wiki/INSIGHT:-node.js-v0.10.x-%EC%84%A4%EC%B9%98

먼저 Node.js 버젼관리자인 `NVM`을 설치하고, 그것으로 Node.js `v8.11.1 LTS`을 설치한다.
```
$ cd && curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.9/install.sh | bash
로그아웃 & 로그인
$ nvm ls-remote | grep 'v8.11.1'
$ nvm install v8.11.1
$ nvm ls && node -v && npm -v
```

다음과 같이 출력되면 성공
```
->      v8.11.1
default -> v8.11.1
node -> stable (-> v8.11.1) (default)
stable -> 8.11 (-> v8.11.1) (default)
iojs -> N/A (default)
lts/* -> lts/carbon (-> v8.11.1)
lts/argon -> v4.9.1 (-> N/A)
lts/boron -> v6.14.1 (-> N/A)
lts/carbon -> v8.11.1
v8.11.1
5.6.0
```

## `zny-nomp` 다운로드 및 설치
```
$ cd && git clone https://github.com/cryptozeny/zny-nomp.git && cd zny-nomp/ && git checkout master && npm update
```

다음과 같이 성공
```
npm notice created a lockfile as package-lock.json. You should commit this file.
+ body-parser@1.17.1
+ mysql@2.13.0
+ async@2.3.0
+ bignum@0.12.5
+ compression@1.6.2
+ dateformat@2.0.0
+ extend@3.0.0
+ colors@1.1.2
+ express@4.15.2
+ dot@1.1.1
+ node-watch@0.5.2
+ redis@2.7.1
+ request@2.81.0
+ nonce@1.0.4
+ node-json-minify@1.0.0
+ stratum-pool@0.1.6
added 193 packages in 40.404s
```

## `zny-nomp` 설정
폴더이동후, 파일복제후, `WARN` 서버주소 `123.123.123.123`로 문자열치환. 각자의 서버IP로 바꾼다.
```
$ cd ~/zny-nomp && cp config_example.json config.json && sed -i 's/cryppit.com/123.123.123.123/g' ~/zny-nomp/config.json
```

