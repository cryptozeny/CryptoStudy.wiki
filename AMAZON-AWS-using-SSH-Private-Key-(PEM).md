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



scp
```
scp -r -i ~/mypem.pem /home/$USER/.sugarchain/testnet4/chainstate/ ubuntu@amazonaws.com:~/chainstate/
```

rsync
```
rsync -avzu -e "ssh -i ~/mypem.pem" /home/$USER/.sugarchain/testnet4/chainstate/ ubuntu@amazonaws.com:~/chainstate/
```