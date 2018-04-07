## 비트코인/라이트코인 환경설치 종합

#### 비트코인 저장소를 추가. 이유는 libdb4.8-dev libdb4.8++-dev 두 개를 설치하기 위함이다.

```$ sudo add-apt-repository ppa:bitcoin/bitcoin```
```$ sudo apt-get update```

#### 나머지 모두 설치

```$ sudo apt-get install software-properties-common libdb4.8-dev libdb4.8++-dev build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils libboost-all-dev libminiupnpc-dev libzmq3-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev```

그냥 이렇게 하면 됨