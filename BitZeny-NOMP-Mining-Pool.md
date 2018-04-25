# NOMP 마이닝풀 만들기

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

$ sudo add-apt-repository ppa:bitcoin/bitcoin -y && sudo apt-get update -y && sudo apt-get install -y software-properties-common libdb4.8-dev libdb4.8++-dev build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils libboost-all-dev libminiupnpc-dev libzmq3-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev && cd && git clone https://github.com/BitzenyCoreDevelopers/bitzeny.git && cd bitzeny/ && git checkout z2.0.x && ./autogen.sh && ./configure && make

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

다음과 같은 메세지가 나오면서 시간이 `약 30분` 정도 소요된다. 다운받은 블록데이터를 검증하는 과정이다. `Ctrl+C`로 종료되지 않는다. 기다리는 방법밖에 없다. `WARN` 도저히 안되겠으면 `killall -9 bitzenyd`로 종료할수는 있지만 추천하지 않는다. 이럴경우 블록체인 데이터가 망가져 다시 다운로드 받아야 할수도 있다.
```
init message: Loading block index from disk...
```

