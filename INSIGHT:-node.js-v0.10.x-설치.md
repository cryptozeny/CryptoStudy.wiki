# 설명

node.js 0.10.x 버젼은 구버젼이다. 일반적인 방법으로는 되지 않고, NVM 이라는 노드 패키지 관리자를 사용한다. 그래서 NVM을 먼저 설치하고, NVM으로 NODE.JS 버젼을 선택하여 설치한다.

# NVM 설치

설치스크립트 다운로드 및 설치

```
$ cd && curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.9/install.sh | bash
```

배쉬 로딩 및 컴플리션 설정

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

배쉬에 추가되었는지 확인, 마지막 3줄이 추가되었다.

```
$ cat ~/.bashrc
```

# NODE 설치

설치할수 있는 버젼을 확인

```
$ nvm ls-remote
```

v0.10.x 버젼을 설치: 정확히 말하면 `v0.10.48` 버젼이 설치된다. 다른버젼을 선택하면 문제가 발생했다. 부팅시 경고가 뜬다거나...

```
$ nvm install 0.10
```

설치확인

```
$ nvm ls
```

이런식으로 현재 버젼을 알려준다.
```ssh
->     v0.10.48  
default -> 0.10 (-> v0.10.48)  
node -> stable (-> v0.10.48) (default)  
stable -> 0.10 (-> v0.10.48) (default)  
iojs -> N/A (default)  
lts/* -> lts/carbon (-> N/A)  
lts/argon -> v4.9.1 (-> N/A)  
lts/boron -> v6.14.1 (-> N/A)  
lts/carbon -> v8.11.1 (-> N/A)  
```

버젼확인

`$ node -v`

`v0.10.48` 버젼이 설치되었다. 추천하는 버젼이다.

`$ npm -v`

npm 버젼 `2.15.1` 버젼이 설치되었다.

>재부팅후 재로그인 해야 작동한다.

# 사용하기

`$ npm install` 

# 참고

https://github.com/creationix/nvm

https://bitzeny.info/d/23-bitzeny-insight/6
