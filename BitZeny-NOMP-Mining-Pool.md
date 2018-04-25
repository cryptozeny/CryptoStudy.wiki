# NOMP 마이닝풀 만들기

## 하드웨어 요구사항
* 2 CPU
* 4096 RAM
* 50gb SSD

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


