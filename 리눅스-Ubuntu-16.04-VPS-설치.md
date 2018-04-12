# locale
locale: Cannot set LC_ALL to default locale: No such file or directory

https://www.digitalocean.com/community/questions/language-problem-on-ubuntu-14-04

해결방법

`# export LANGUAGE="en_US.UTF-8" && echo 'LANGUAGE="en_US.UTF-8"' >> /etc/default/locale && echo 'LC_ALL="en_US.UTF-8"' >> /etc/default/locale`

***

# change hostname
https://www.vultr.com/docs/how-to-change-your-hostname-on-ubuntu

호스트네임 변경:

`# hostnamectl set-hostname FUTABA_ANZU`

호스트네임 확인:

`# hostname`

한번에:
`hostnamectl set-hostname FUTABA_ANZU && hostname`

호스트네임 추가변경:

`$ cat /etc/hosts`

  `127.0.0.1	  localhost`

  `127.0.1.1	  guest`

이 guest를 바꾼 호스트네임으로 바꾼다. 안바꾸면 경고가 자꾸 뜬다.

***

# add sudo user
https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart

유저생성:

`# adduser HONDA_MIO`

유저변경(슈퍼유저):

`# usermod -aG sudo HONDA_MIO`

사용자변경:

`# su - HONDA_MIO`

권한 테스트:

`HONDA_MIO$ sudo ls -la /root`

한번에:

`adduser HONDA_MIO && usermod -aG sudo HONDA_MIO && su - HONDA_MIO`

***

# connect

접속방법: 호스트네임으로 바로 접속은 안된다. 

$ ssh HONDA_MIO@아이피주소 

로그인하면 다음과 같다. 사용자 이름은 혼다미오, 컴퓨터이름은 안즈후타바.

HONDA_MIO@ANZU_FUTABA:~$
