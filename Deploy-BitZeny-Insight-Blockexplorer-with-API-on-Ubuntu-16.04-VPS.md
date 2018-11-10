# 목적

[비트제니 인사이트 온라인 블록체인 탐색기](https://zeny.insight.monaco-ex.org/)를 구축한다. 어디서나 서버에 접속하여 현재블록 및 전송현황을 확인할수 있다. 또한 API를 활용하여 모바일지갑 서비스가 가능해진다.

# 구성

비트제니 인사이트 블록탐색기는 총 4개의 부분으로 이루어져 있다.

1. **bitzeny**: 비트제니 코어월렛 클라이언트. `RPC calls`를 통해 `insight`의 블록체인 데이터를 싱크한다.
<br/> https://github.com/cryptozeny/bitzeny

2. **insight-api-bitzeny**: 인사이트는 `API`와 `UI` 부분이 분리되어있다. 이것은 `API`부분. 요구사항 `Node.js v0.10.48`
<br/> https://github.com/cryptozeny/insight-api-bitzeny

3. **insight-ui-bitzeny**: 인사이트의 `UI`부분이다. 웹 프론트엔드쪽으로 [부트스트랩](http://bootstrapk.com/)으로 작성되었다. 요구사항 `Node.js v0.10.48`
<br/> https://github.com/cryptozeny/insight-ui-bitzeny

4. **bitcore-bitzeny**: API부분에서 동작한다. 비트제니 코어월렛과 통신한다.
<br/> https://github.com/cryptozeny/bitcore-bitzeny

***

# VPS 접속 및 설치

서버사이드에 설치하기위해 Ubuntu 16.04.4 VPS 를 사용한다. Vultr 혹은 Conoha에서 해보자. 하지만 [Vultr](https://www.vultr.com/?ref=7384336)를 추천한다. 레퍼럴 링크로 가입하면 보너스가 있다. 서버사양은 기본인 1cpu/2048ram/40ssd 정도면 가능하다.

### 접속

`ssh`로 접속한다
```bash
$ ssh root@123.345.567.789
```
접속한 서버의 IP를 확인하기
```bash
ifconfig | grep 'inet addr'
```

### 로케일 문제 해결: 
한국어 로케일로 되어있어 전부 영어(en_US.UTF-8)로 변경

```bash
# export LANGUAGE="en_US.UTF-8" && echo 'LANGUAGE="en_US.UTF-8"' >> /etc/default/locale && echo 'LC_ALL="en_US.UTF-8"' >> /etc/default/locale
```

적용하려면 재부팅한다
```bash
# reboot
```

### 호스트네임 변경: 
(옵션) 안해도된다. 하지만 `토모에_마미`로 변경해보자.

```bash
# hostnamectl set-hostname TOMOE_MAMI && hostname
```

호스트파일을 변경한다.
```bash
# nano /etc/hosts
```

다음과 같이 고친다.

```bash
127.0.0.1	localhost
127.0.1.1	guest

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

127.0.0.1 TOMOE_MAMI
::1       TOMOE_MAMI
```
### SUDO USER 추가:
root를 사용하지 않고, 일반유저에 sudo 권한을 추가한다. 추천하는 방법이다.

유저생성

서버이름은 `토모에_마미`이기 때문에 사용자는 `큐베`로 해보겠다.

```
# adduser KYUBEY
```

다음과 같이 패스워드를 입력한다. 개인정보는 쓰지말자. 마지막에 Y 한다.
```bash
New password: 
Retype new password: 
passwd: password updated successfully
Changing the user information for KYUBEY
Enter the new value, or press ENTER for the default
	Full Name []: 
	Room Number []: 
	Work Phone []: 
	Home Phone []: 
	Other []: 
Is the information correct? [Y/n]
```

유저권한 승급

```
# usermod -aG sudo KYUBEY
```

사용자 변경: 실행하면 사용자 프롬프트가 `root`에서 `KYUBEY`로 변경된다.

```
# su - KYUBEY
```

권한테스트

```
KYUBEY$ sudo ls -la /root
```

재부팅한다
```bash
$ sudo reboot
```

새로운유저(큐베)로 재로그인
```bash
$ ssh KYUBEY@123.345.567.789
```

VPS 설치는 끝났다. 다음으로 넘어간다.

# 1. bitzeny 설치

**bitzeny**: 비트제니 코어월렛 클라이언트. RPC calls를 통해 insight의 블록체인 데이터를 싱크한다.
<br/> https://github.com/cryptozeny/bitzeny

### 클론

홈폴더(`/home/KYUBEY`)를 작업폴더로 사용하겠다.

```bash
$ cd && git clone https://github.com/cryptozeny/bitzeny.git
```

### 관련 디펜던시 설치

비트제니의 디펜던시는 비트코인과 동일하다. 다음과 같이 설치한다. [비트코인 빌드 설명서 참고](https://github.com/cryptozeny/CopyCoinStudy/blob/master/build-unix-%ED%95%9C%EA%B5%AD%EC%96%B4%EB%B2%88%EC%97%AD.md)

```bash
$ sudo add-apt-repository ppa:bitcoin/bitcoin -y && sudo apt-get update -y && sudo apt-get install -y software-properties-common libdb4.8-dev libdb4.8++-dev build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils libboost-all-dev libminiupnpc-dev libzmq3-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev
```

### 비트제니 빌드

빌드: 듀얼코어 및 쿼드코어는 `make -j2` 및 `make -j4` 옵션으로 더 빠르게 빌드가 가능하다. 일반적인 노트북 컴퓨터 기준으로 `약 15분` 정도 걸린다.

```bash
$ cd && cd bitzeny && ./autogen.sh && ./configure && make
```

(옵션) 혹시나 `메모리가 부족`하여 빌드가 중단된다면 다음으로 재구성하고 다시 빌드를 시도한다.

```bash
$ make clean
$ ./configure CXXFLAGS="--param ggc-min-expand=1 --param ggc-min-heapsize=32768"
$ make
```

### 비트제니 실행

서버사이드이기 때문에 QT GUI 없이 CLI 환경에서 진행한다. 실행하면 블록체인 데이터를 다운로드하는 싱크가 시작되며 약 3일 정도 소요된다. 계속 켜놓고 다음 작업을 계속한다.

옵션 `-daemon` 을 사용하여 데몬으로 실행하고 다음작업이 가능하게 한다.
```bash
$ cd && cd bitzeny && ./src/bitzenyd -daemon
```

다음과 같이 비트제니 서버 데몬이 실행된다.

```bash
BitZeny server starting
```

### 비트제니 설정

인사이트 API를 사용하려면 `RPC calls`를 사용하기에 이것을 설정한다.
```bash
$ nano ~/.bitzeny/bitzeny.conf
```

다음을 작성하고 `ctrl + o` 및 `enter` 로 저장하고 `ctrl + x` 로 종료
```conf
server=1
whitelist=127.0.0.1
rpcallowip=127.0.0.1
#txindex=1
#addressindex=1
#timestampindex=1
#spentindex=1
#zmqpubrawtx=tcp://127.0.0.1:29332
#zmqpubhashblock=tcp://127.0.0.1:29332
rpcallowip=127.0.0.1
rpcuser=user
rpcpassword=pass
#uacomment=bitcore
```

중요한것은 `rpcuser` 및 `rpcpassword` 기억해 놓는다. `user` 및 `pass` 이다. 그런데 이것을 변경하면 api 작동을 안한다. 원인은 다음과같다.

```ssh
$ cat ~/insight-api-bitzeny/config/config.js | grep pass
  pass: process.env.BITCOIND_PASS || 'pass',
```

### 비트제니 종료후 재실행

`bitzeny.conf`를 작성했으니 비트제니를 재실행 해야한다. 다음으로 종료한다.
```bash
$ killall bitzenyd
```

다음으로 재실행한다.
```bash
$ cd && cd bitzeny && ./src/bitzenyd -daemon
```

### 비트제니 작동확인

다음으로 비트제니 디버그로그 `debug.log`를 확인한다. 1초 간격으로 로그파일의 마지막 15줄을 화면에 주기적으로 출력한다. 처음엔 에러가 많이 나는것이 정상이다.

```bash
cd && while sleep 1; do tail -n 15 ~/.bitzeny/debug.log; done
```

연결된 노드를 확인해보자. 만약 기다려도 아무것도 뜨지 않는다면 무엇인가 잘못된 것이다.
```bash
$ cd && ./bitzeny/src/bitzeny-cli getpeerinfo
```

현재까지 싱크된 블록을 확인하자. 싱크가 끝나기 전까지는 `0`으로 표시될것이다.
```bash
$ cd && ./bitzeny/src/bitzeny-cli getpeerinfo
```

블록체인 데이터베이스 정보를 확인하자. 싱크가 끝나기 전까지는 `error code: -10` 출력되는것이 정상이다.
```bash
$ cd && ./bitzeny/src/bitzeny-cli getblocktemplate
```

아마 다음과 같은 출력결과를 보일것이다. 현재 블록체인을 다운로드 중이다. 완료는 `약 3일` 정도 걸린다. 하지만 싱크가 완료되지 않아도 인사이트는 경고메세지와 함께 작동한다.
```bash
error code: -10
error message:
BitZeny is downloading blocks...
```

비트제니 다운로드 현황을 확인하려면 다음을 실행한다. `약 3.4G`
```
$ cd && cd .bitzeny/ && du -hs
3.4G
```

이렇게 비트제니 설치는 마무리 되었다. 이제 인사이트 설치로 넘어간다.

# 2. 인사이트 API 설치
**insight-api-bitzeny**: 인사이트는 API와 UI 부분이 분리되어있다. 이것은 API부분
<br/> https://github.com/cryptozeny/insight-api-bitzeny

인사이트는 API 및 UI 가 분리되어있다. API를 먼저 설치하고 UI로 넘어간다. 먼저 인사이트를 설치하기전에 `Node.js`를 설치한다. 이것은 자바스크립트로 이루어진 개발환경이다. 자세한사항은 다음을 참고: [INSIGHT: node.js v0.10.x 설치](https://github.com/cryptozeny/CopyCoinStudy/wiki/INSIGHT:-node.js-v0.10.x-%EC%84%A4%EC%B9%98) 

### Node.js 설치

인사이트 구축에 필요한 노드 버젼은 `v0.10.48`이다 이것은 구버젼이기 때문에 일반적인 방법으로는 설치가 불가능하다. 패키지 버젼 관리자인 NVM을 사용하여 해결한다.

자세한 사항은 다음을 확인한다:
[NVM GITHUB](https://github.com/creationix/nvm)
[비트제니 개발자 노트](https://bitzeny.info/d/23-bitzeny-insight/27)

노드 패키지관리자 NVM 설치
```bash
$ cd && curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.9/install.sh | bash 
```

NVM 설정
```bash
$ export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion" # This loads nvm bash_completion 
엔터를 한번 입력
```

NVM 설정 확인
```bash
$ tail -n 3 ~/.bashrc
```

다음과 같이 출력될 것이다.
```bash
fi

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

NVM의 설치를 확인한다. `nvm` 이라는 메세지가 나오면 성공.
```bash
$ command -v nvm
```

NVM의 설치가 완료되었다. 다음으로 `NODE.JS v0.10.48` 설치로 넘어간다.

### NODE.JS v0.10.48 설치

설치가능한 버젼의 리스트를 확인
```bash
$ nvm ls-remote
```

설치
```bash
$ nvm install v0.10.48
```

설치확인
```bash
$ nvm ls
```

다음과 같이 출력된다. N/A 로 표시되는것은 이 버젼은 구버젼이고 지원이 만료된 버젼이라는 뜻이다. 추후 업데이트를 하는것이 좋겠다. >> TODO
```npm
->     v0.10.48
default -> v0.10.48
node -> stable (-> v0.10.48) (default)
stable -> 0.10 (-> v0.10.48) (default)
iojs -> N/A (default)
lts/* -> lts/carbon (-> N/A)
lts/argon -> v4.9.1 (-> N/A)
lts/boron -> v6.14.1 (-> N/A)
lts/carbon -> v8.11.1 (-> N/A)
```

버젼확인: 각각 node `v0.10.48` 및 npm `2.15.1`로 확인된다. 
```bash
$ node -v
v0.10.48
$ npm -v
2.15.1
```

재부팅하고 다시 로그인한다. 비트제니도 재실행시킨다. 

재부팅
```bash
$ sudo reboot
```

로그인
```bash
$ ssh KYUBEY@123.345.567.789
```

> 주의: 재부팅 할 경우엔 반드시 비트제니 `bitzenyd` 도 재실행 시킨다.

비트제니 재실행
```bash
$ cd && cd bitzeny && ./src/bitzenyd -daemon && cd
```

비트제니 연결된 노드 재확인
```bash
$ cd && ./bitzeny/src/bitzeny-cli getpeerinfo
```

NODE.JS 설치가 완료되었다. 인사이트 설치로 넘어간다.

### 인사이트 API 클론 및 빌드
```bash
$ cd && git clone https://github.com/cryptozeny/insight-api-bitzeny.git && cd insight-api-bitzeny && npm install
```
수많은 `WARN`이 뜨겠지만 정상이다. 에러가 없었다면 빌드 및 설치가 성공했다.

만약 `ERR`가 나온다면 문제가 생긴것이다. 다음으로 초기화 하고 문제를 해결하고 다시 시도한다.

`package.json`파일에서 `winston 2.4.1` 확인. 3.0이상이면 안됨
```
cat node_modules/winston/package.json | grep winston
```

(옵셥) 빌드 초기화
```bash
$ cd && cd insight-api-bitzeny && rm -r node_modules
```

### API 테스트

비트제니를 종료하고 RPC포트로 재시작하고 API 테스트
```bash
$ killall bitzenyd
$ cd && ./bitzeny/src/bitzenyd -rpcport=19252 &
$ cd && cd insight-api-bitzeny && node insight.js
```

다음과같이 출력되면 성공
```ssh
    ____           _       __    __     ___          _ 
   /  _/___  _____(_)___ _/ /_  / /_   /   |  ____  (_)
   / // __ \/ ___/ / __ `/ __ \/ __/  / /| | / __ \/ / 
 _/ // / / (__  ) / /_/ / / / / /_   / ___ |/ /_/ / /  
/___/_/ /_/____/_/\__, /_/ /_/\__/  /_/  |_/ .___/_/   
                 /____/                   /_/           

						v0.2.18

info: insight server listening on port 3001 in development mode
info: -------------------------------------------------------
info: - Bitcoin Core version >0.10 only works with RPC sync -
info: - Set the env variable INSIGHT_FORCE_RPC_SYNC = 1     -
info: -------------------------------------------------------
```

# 3. 인사이트 UI 설치
**insight-ui-bitzeny**: 인사이트의 UI부분이다. 웹 프론트엔드쪽으로 [부트스트랩](http://bootstrapk.com/)으로 작성되었다. 요구사항 `Node.js v0.10.48`
<br/> https://github.com/cryptozeny/insight-ui-bitzeny

### 인사이트 UI 클론 및 빌드
```bash
$ cd && git clone https://github.com/cryptozeny/insight-ui-bitzeny.git && cd insight-ui-bitzeny && npm install
```

에러가 없었다면 UI설치가 끝났다. 이제 인사이트를 작동시켜보자

### 인사이트 실행

비트제니를 종료하고 RPC포트로 재시작하고 API 테스트
```bash
$ killall bitzenyd
$ cd && ./bitzeny/src/bitzenyd -rpcport=19252 -rpcport=9252 &

인사이트 UI 폴더로 이동
```bash
$ cd && cd insight-ui-bitzeny 
```

인사이트 실행
```bash
$ INSIGHT_FORCE_RPC_SYNC=1 INSIGHT_PUBLIC_PATH=public BITCOIND_USER=user BITCOIND_PASS=pass INSIGHT_NETWORK=livenet INSIGHT_PORT=3000 node ../insight-api-bitzeny/insight.js
```

만일 인사이트 접속이 안됐다면 인사이트를 강제로 리셋해본다 `.`의 유무에 주의한다. `insight-bitzeny` 및 `.insight-bitzeny` 다른폴더다.
```ssh
$ mv ~/.insight-bitzeny/ ~/.insight-bitzeny.fail-1/
```

인사이트 웹 접속
http://123.345.567.789:3000/

예제페이지 접속
http://209.250.238.238:3000/

# 현재이슈

비트제니 지갑이 아직 동기화되지 않았는데 인사이트에서는 싱크가 완료된것으로 나온다. 이것은 시간을 두고 기다려야 할것같다. >> TODO

# 이슈해결

다른 컴퓨터에 있는 동기화파일을 `rsync` 복사한다. 블록체인 데이터베이스는 `.bitzeny`폴더에 있으며 `block` 및 `chainstate`폴더에 그 정보가 담겨있다. 나머지 폴더는 지갑정보 및 개인키가 있으므로 절대 전송하면 안된다. `.bitzeny/blocks` 폴더는 약 2.4G 그리고 `.bitzeny/chainstate` 폴더는 약 1.2G로 총 3.6G의 크기다. 

먼저 비트제니를 중지하고 싱크가 미완료된 현재 비트제니 블록체인 데이터를 이름을 바꿔 백업한다.

```bash
$ killall bitzenyd
$ cd && cd .bitzeny
$ mv blocks/ blocks.old/ && mv chainstate/ chainstate.old/
```

### `blocks` 폴더 복사
새로운 터미널을 열고 비트제니 데이터베이스가 다운로드가 완료된 다른 컴퓨터로 새로 로그인한다. 이 컴퓨터사용자 이름은 `사야카`로 가정한다.

```bash
$ ssh SAYAKA@123.123.123.123
$ cd && cd .bitzeny
$ rsync -avzu -e 'ssh' blocks/ SAYAKA@123.123.123.123:~/.bitzeny/blocks/
```

다음과 같이 `blocks` 폴더가 `큐베` >> `사야카` 전송이 완료되었다.
```bash
sent 1,545,388,569 bytes  received 3,430 bytes  2,548,049.46 bytes/sec
total size is 2,305,182,777  speedup is 1.49
```

### `chainstate` 폴더 복사
```bash
$ cd && cd .bitzeny
$ rsync -avzu -e 'ssh' chainstate/ SAYAKA@123.123.123.123:~/.bitzeny/chainstate/
```

다음과 같이 `chainstate` 폴더가 `큐베` >> `사야카` 전송이 완료되었다.
```ssh
sent 810,961,321 bytes  received 11,356 bytes  4,371,820.36 bytes/sec
total size is 1,218,343,935  speedup is 1.50
```

# 데몬으로 실행하기

데몬으로 실행하면 터미널을 닫아도 계속 유지가된다. `sh` 스크립트를 만들고 `log` 파일을 만든다
```ssh
$ cd
$ nano insight-startup.sh
```

다음을 작성한다
```bash
#!/bin/bash
INSIGHT_FORCE_RPC_SYNC=1 INSIGHT_PUBLIC_PATH=public BITCOIND_USER=user BITCOIND_PASS=pass INSIGHT_NETWORK=livenet INSIGHT_PORT=3000 node ../insight-api-bitzeny/insight.js
```

로그파일을 만든다
```ssh
$ cd
$ touch insight-log.log
```

실행권한 주고 로그를 기록하면서 실행하기
```ssh
$ cd
$ chmod +x insight-startup.sh
$ cd insight-ui-bitzeny
$ setsid ~/insight-startup.sh > ~/insight-log.log 2>&1 < ~/insight-log.log &
```

로그확인
```ssh
$ while sleep 1; do tail -n 10 ~/insight-log.log; done
```

### 데몬종료
데몬 노드검색
```
$ ps aux | grep node
```

데몬 노드종료
```
$ kill -9 PID넘버
```

# 현재이슈

다음과 같이 `info: status: [NaN%]` 으로 출력됨

```ssh
~/insight-ui-bitzeny$ INSIGHT_FORCE_RPC_SYNC=1 INSIGHT_PUBLIC_PATH=public BITCOIND_USER=user BITCOIND_PASS=pass INSIGHT_NETWORK=livenet INSIGHT_PORT=3000 node ../insight-api-bitzeny/insight.js

    ____           _       __    __     ___          _ 
   /  _/___  _____(_)___ _/ /_  / /_   /   |  ____  (_)
   / // __ \/ ___/ / __ `/ __ \/ __/  / /| | / __ \/ / 
 _/ // / / (__  ) / /_/ / / / / /_   / ___ |/ /_/ / /  
/___/_/ /_/____/_/\__, /_/ /_/\__/  /_/  |_/ .___/_/   
                 /____/                   /_/           

						v0.2.18

info: insight server listening on port 3000 in development mode
info: Bitcoin Core version  2000100
info: Using RPC sync 
info: Got 0 blocks in current DB, out of 0 block at bitcoind
info: syncing from RPC (slow)
info: Starting from:  000009f7e55e9e3b4781e22bd87a7cfa4acada9e4340d43ca738bf4e9fb8f5ce
info: status: [NaN%]
info: status: [NaN%]
connecting to 127.0.0.1:9253
connected to 127.0.0.1:9253
```

# 이슈해결

비트제니의 블록체인 데이터가 다운로드가 끝나지 않아서 `info: status: [NaN%]`로 표시된다. 하지만 기다리면 해결된다. 강제로 해결하는 방법은 `~/.bitzeny` 폴더의 `blocks` 및 `chainstate` 폴더를 다운로드가 완료된 노드에서 복사하면 된다. 물론 복사 도중 정보가 변경될수 있으니 양쪽의 `bitzenyd`를 모두 종료하고 진행한다.

이처럼 블록카운트가 `0`이 아니라 제대로 표시되면 싱크가 완료된 것이다.
```ssh
$ ~/bitzeny/src/bitzeny-cli getblockcount
1198981
```
# 실행한모습
![Insight BitZeny UI at First Lanch](https://github.com/cryptozeny/image/blob/master/Screenshot%20from%202018-04-20%2019-35-23.png?raw=true)


# 디버깅

### OK

마기카와
http://108.160.130.238:3000/

테스트(일본서버)
http://198.13.49.191:3000/

### NOT SYNCED YET...
테스트(독일서버)
http://209.250.238.238:3000/

# 트러블슈팅

### Q: 인사이트 프로세스가 종료되며 접속이 불가능하다

`bitzenyd` 블록체인 데이터베이스 싱크가 완료되었는지 확인해 본다. 다운로드가 완료되기 전까지는 인사이트가 불시에 종료될수 있다.

테스트: `0`이 아닌 올바른 `block height`가 나온다면 싱크가 완료된것이다.
```ssh
$ ~/bitzeny/src/bitzeny-cli getblockcount
```

인사이트 하드리셋: `rm -rf`도 가능하지만, 안전사고를 막기위해 `mv`를 사용한다.
```ssh
$ mv ~/.insight-bitzeny/ ~/.insight-bitzeny-fail-2/
```

인사이트 재실행
```ssh
$ cd insight-ui-bitzeny/
$ INSIGHT_FORCE_RPC_SYNC=1 INSIGHT_PUBLIC_PATH=public BITCOIND_USER=user BITCOIND_PASS=pass INSIGHT_NETWORK=livenet INSIGHT_PORT=3000 node ../insight-api-bitzeny/insight.js
```