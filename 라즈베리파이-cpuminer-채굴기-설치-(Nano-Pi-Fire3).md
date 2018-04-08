## 라즈베리파이 옥타코어 모델

Nano Pi Fire 3

http://wiki.friendlyarm.com/wiki/index.php/NanoPi_Fire3

## 디스크이미지 만들기

반드시 64비트 이미지를 사용한다. 필자가 사용한 이미지는 이것

s5p6818-friendly-core-xenial-4.4-arm64-20180324.img.zip

## 접속

사용자이름 pi 
비밀번호 pi 

`$ ssh pi@192.168.x.x`

## 부팅후 필수

### 업데이트

`$ sudo apt-get update` (업그레이드는 굳이 하지 않는다)

### 배쉬 오토컴플리션 설치 (기본인데 없다...)

`$ sudo apt-get install bash-completion`

로그아웃 후 재로그인 하면 작동한다.

### 보안업데이트 자동설정  (-d 은 자세하게 출력하는 옵션)

`$ sudo apt-get install unattended-upgrades`

`$ sudo unattended-upgrades -d`

### 설정

`$ sudo npi-config`

#### 설정에서 바꿀것

Hostname: 기본이 NanoPiFire3 인데 마음에 드는걸로 바꾼다. 호스트네임을 바꾼 후로는 ip 주소 대신에 다음과 같이 ssh 접속이 가능하다. 물론 로컬네트워크에서만 가능.

$ ssh pi@바꾼호스트네임

Password: 안바꿔도 무방하지만 보안을 위해

Change Timezone: 안바꾸면 채굴할때 시간이 안맞게 나온다.


