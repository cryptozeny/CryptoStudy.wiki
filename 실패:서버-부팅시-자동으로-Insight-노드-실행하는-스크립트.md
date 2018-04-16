# 노드 만들기

생략...

# 스크립트 만들기

`$ cd anzucoin-node-2`
`$ nano startup-insight.sh`

다음을 작성한다

>`#!/bin/bash`  
>`cd /home/cryptozeny/anzucoin-node-2`  
>`../litecore-node/bin/litecore-node start`  

# 스크립트 실행권한 부여

$ chmod +x startup-insight.sh

# 크론탭에 등록

$ crontab -e

다음을 작성한다: `sleep 10` 은 없어도 무방하지만 서버부팅이 늦을경우를 대비한 안전성 확보차원. 10초를 기다렸다 실행한다.

>`@reboot         sleep 10`  
>`@reboot         /home/cryptozeny/anzucoin-node-2/startup-insight.sh`  

# 재부팅후 확인

`$ top`

실패했다. 나중에 다시시도