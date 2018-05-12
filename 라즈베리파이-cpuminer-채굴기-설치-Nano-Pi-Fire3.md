## 라즈베리파이 옥타코어 모델

Nano Pi Fire 3

http://wiki.friendlyarm.com/wiki/index.php/NanoPi_Fire3

## 디스크이미지 만들기

채굴속도 때문에 64비트 이미지를 추천한다. 필자가 사용한 이미지는 이것

```
s5p6818-friendly-core-xenial-4.4-arm64-20180324.img.zip
```

## 접속

```
사용자이름 pi 
비밀번호 pi 
```

```
$ ssh pi@192.168.x.x
```

## 부팅후 필수

### 업데이트

`upgrade`는 굳이 안해도 될것같다.
```
$ sudo apt-get update
```

### 배쉬 오토컴플리션 설치 (기본인데 없다...)

```
$ sudo apt-get install bash-completion
```

로그아웃 후 재로그인 하면 작동한다.

### (옵션) 보안업데이트 자동설정  (-d 은 자세하게 출력하는 옵션)

```
$ sudo apt-get install unattended-upgrades
```

```
$ sudo unattended-upgrades -d
``` 
(오래걸린다 10분 정도)

### 설정

```
$ sudo npi-config
```

#### 설정에서 바꿀것

**Hostname**: 기본이 NanoPiFire3 인데 마음에 드는걸로 바꾼다. 호스트네임을 바꾼 후로는 ip 주소 대신에 다음과 같이 ssh 접속이 가능하다. 물론 로컬네트워크에서만 가능.

`$ ssh pi@바꾼호스트네임`

**Password**: 안바꿔도 무방하지만 보안을 위해

**Change Timezone**: 안바꾸면 채굴할때 시간이 안맞게 나온다.

### 로케일문제

다음과 같은 경고가 발생한다. 에러는 아니고 단순 알림이니 안심하자.

> perl: warning: Setting locale failed.
> perl: warning: Please check that your locale settings:
> 	LANGUAGE = (unset),
> 	LC_ALL = (unset),
> 	LC_TIME = "ko_KR.UTF-8",
> 	LC_MONETARY = "ko_KR.UTF-8",
> 	LC_ADDRESS = "ko_KR.UTF-8",
> 	LC_TELEPHONE = "ko_KR.UTF-8",
> 	LC_NAME = "ko_KR.UTF-8",
> 	LC_MEASUREMENT = "ko_KR.UTF-8",
> 	LC_IDENTIFICATION = "ko_KR.UTF-8",
> 	LC_NUMERIC = "ko_KR.UTF-8",
> 	LC_PAPER = "ko_KR.UTF-8",
> 	LANG = "en_US.UTF-8"
>     are supported and installed on your system.
> perl: warning: Falling back to a fallback locale ("en_US.UTF-8").

다음과 같이 해결한다.

```
$ sudo su
# export LANGUAGE="en_US.UTF-8" && echo 'LANGUAGE="en_US.UTF-8"' >> /etc/default/locale && echo 'LC_ALL="en_US.UTF-8"' >> /etc/default/locale
# exit
```
재부팅 한다.

### cpuminer 다운로드

#### 홈폴더로 이동

```
$ cd
```

#### 소스 다운로드

```
$ git clone https://github.com/macchky/cpuminer.git
```

#### 디펜던시 설치

`$ sudo apt-get install build-essential libcurl4-openssl-dev`

`$ suto apt-get install automake`

#### 빌드

cpuminer폴더로 이동

`$ cd cpuminer`

컴파일

`$ ./autogen.sh && ./nomacro.pl && ./configure CFLAGS="-O3" && make`

실행

`$ ./minerd`

#### SD CARD 복사하기

채굴기가 여러대일경우 sd카드를 복사하여 쉽게 복제가 가능하다. 번호: 일반적으로 b = sdb

SD카드를 이미지로 복사하기 (SD >> IMG)

`$ sudo dd bs=4M if=/dev/sd번호 | gzip > 채굴기SD카드.img.gz`

복사된 이미지를 SD카드로 복제 (IMG >> SD)

`$ gunzip --stdout 채굴기SD카드.img.gz | sudo dd bs=4M of=/dev/sd번호`
