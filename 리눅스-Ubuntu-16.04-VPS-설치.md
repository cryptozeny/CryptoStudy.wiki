# locale
한국어 로케일이 들어가서 에러가 난다. 중요한 에러는 아니지만 아무래도 신경쓰이므로 모두 `en_US.UTF-8`로 고친다.
locale: Cannot set LC_ALL to default locale: No such file or directory

https://www.digitalocean.com/community/questions/language-problem-on-ubuntu-14-04

해결방법

```
# export LANGUAGE="en_US.UTF-8"
# echo 'LANGUAGE="en_US.UTF-8"' >> /etc/default/locale
# echo 'LC_ALL="en_US.UTF-8"' >> /etc/default/locale
```

한번에
```
# export LANGUAGE="en_US.UTF-8" && echo 'LANGUAGE="en_US.UTF-8"' >> /etc/default/locale && echo 'LC_ALL="en_US.UTF-8"' >> /etc/default/locale
```

확인
```
# cat /etc/default/locale
LANGUAGE="en_US.UTF-8"
LC_ALL="en_US.UTF-8"
```

```
재부팅
```

다시확인: 다음과 같이 모두 영어 `en_US.UTF-8`로 바뀌었다. 서버에서는 가급적 영어만 쓰자.
```
# locale
LANG=en_US.UTF-8
LANGUAGE=en_US.UTF-8
LC_CTYPE="en_US.UTF-8"
LC_NUMERIC="en_US.UTF-8"
LC_TIME="en_US.UTF-8"
LC_COLLATE="en_US.UTF-8"
LC_MONETARY="en_US.UTF-8"
LC_MESSAGES="en_US.UTF-8"
LC_PAPER="en_US.UTF-8"
LC_NAME="en_US.UTF-8"
LC_ADDRESS="en_US.UTF-8"
LC_TELEPHONE="en_US.UTF-8"
LC_MEASUREMENT="en_US.UTF-8"
LC_IDENTIFICATION="en_US.UTF-8"
LC_ALL=en_US.UTF-8
```

***

# timezone
다음으로 현재 타임존을 확인한다.
```ssh
$ cat /etc/timezone 
Etc/UTC
```

다음 커맨드로 `Seoul`로 바꾼다. 이것이 안맞으면 메세지에서 서울시간과 다르게 출력되어 혼란이 생긴다.
```ssh
$ sudo timedatectl set-timezone Asia/Seoul
```

***

# change hostname
https://www.vultr.com/docs/how-to-change-your-hostname-on-ubuntu

호스트네임 변경:

```
# hostnamectl set-hostname FUTABA_ANZU
```

호스트네임 확인:

```
# hostname
```

한번에:
```
# hostnamectl set-hostname FUTABA_ANZU && hostname
```

`host`파일을 편집
```
# nano /etc/hosts
```

다음과 같이 변경한다
```
127.0.0.1	localhost
127.0.1.1	guest

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

127.0.0.1 FUTABA_ANZU
::1       FUTABA_ANZU
```

```
재부팅
```

***

# add sudo user
https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart

유저생성:

```
# adduser HONDA_MIO
```

유저변경(슈퍼유저):

```
# usermod -aG sudo HONDA_MIO
```

사용자변경:

```
# su - HONDA_MIO
```

권한 테스트:

```
HONDA_MIO$ sudo ls -la /root
```

한번에:

```
# adduser HONDA_MIO && usermod -aG sudo HONDA_MIO && su - HONDA_MIO
```

***

# connect

접속방법: 호스트네임으로 바로 접속은 안된다. 

```
$ ssh HONDA_MIO@아이피주소 
```

로그인하면 다음과 같다. 사용자 이름은 혼다미오, 컴퓨터이름은 안즈후타바.

```
HONDA_MIO@ANZU_FUTABA:~$
```

***

# AMAZON AWS 사용시 SSH Private Key (PEM) 사용법

https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html

가입시 pem 키를 (강제로) 줄거다.

```
$ chmod 400 비밀열쇄.pem
```

이렇게 권한설정을 하고

```
$ ssh -i /알맞은/경로/비밀열쇄.pem 마도카@호무라.월드
```

이렇게 로그인 한다. 사용자명=마도카, 서버명=호무라.월드
