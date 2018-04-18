# 스크립트 만들기

`$ cd anzucoin-node-2 $ nano startup-insight.sh`

다음을 작성한다

>`#!/bin/bash`  
>`cd /home/cryptozeny/anzucoin-node-2`  
>`../litecore-node/bin/litecore-node start`  

# run bash script as daemon

https://stackoverflow.com/questions/19233529/run-bash-script-as-daemon?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa


# 데몬으로 실행하기

문법

`$ setsid myscript.sh >/dev/null 2>&1 < /dev/null &`

로그파일 남기기: /dev/null 을 로그파일 위치로 대체

`$ setsid /경로/스크립트.sh > /로그파일/위치/로그.log 2>&1 < /로그파일/위치/로그.log &`

사용사례

`$ setsid /home/cryptozeny/anzucoin-node-2/startup-insight.sh >/home/cryptozeny/zz-test-insight.log 2>&1 < /home/cryptozeny/zz-test-insight.log &`

# 로그파일 확인하기

매 1초마다 마지막 10줄씩 확인

`$ while sleep 1; do tail -n 10 zz-test-insight.log; done`

# 노드 서비스 중단

https://stackoverflow.com/questions/10522532/stop-node-js-program-from-command-line?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa

노드검색  
`$ ps aux | grep node`

노드킬  
`$ kill -9 PID넘버`

