coind 실행
```
$ ./src/qt/litecoin-qt -addnode=198.13.46.197 -addnode=163.44.174.213 -port=9333 -rpcport=9332 -gen=1 -4way=1 -server=1 -rpcuser=user -rpcpassword=pass
```

cpuminer 다운로드후, 디펜던시 설치후, `v2.6.0-kawaii` 브랜치로 옮긴후, 빌드
```
$ cd
$ git clone https://github.com/cryptozeny/cpuminer.git
$ sudo apt-get install build-essential libcurl4-openssl-dev
$ cd cpuminer && git checkout v2.6.0-kawaii
$ ./autogen.sh && ./nomacro.pl && ./configure CFLAGS="-O3" && make
```

cpuminer
```
$ ./minerd -a scrypt -o localhost:9332 -t 4 -u user -p pass --coinbase-addr=LW2d5h3JBgg8GT5n67VHfp75rEbsBhDiBn
```

다음과 같이 채굴이 가능하면 성공. 채굴성공시 `kawaii!!!` 메세지가 출력된다.
```
[2018-04-23 20:09:38] 4 miner threads started, using 'scrypt' algorithm.
[2018-04-23 20:09:38] Long-polling activated for http://localhost:9332
[2018-04-23 20:09:39] thread 0: 4104 hashes, 8.24 khash/s
[2018-04-23 20:09:39] thread 2: 4104 hashes, 7.28 khash/s
[2018-04-23 20:09:39] thread 3: 4104 hashes, 6.45 khash/s
[2018-04-23 20:09:39] thread 1: 4104 hashes, 5.38 khash/s
[2018-04-23 20:09:56] LONGPOLL pushed new work
[2018-04-23 20:09:56] thread 3: 112632 hashes, 6.50 khash/s
[2018-04-23 20:09:56] thread 0: 113616 hashes, 6.51 khash/s
[2018-04-23 20:09:56] thread 2: 103248 hashes, 5.93 khash/s
[2018-04-23 20:09:56] thread 1: 112056 hashes, 6.51 khash/s
[2018-04-23 20:10:16] LONGPOLL pushed new work
[2018-04-23 20:10:16] thread 1: 126384 hashes, 6.34 khash/s
[2018-04-23 20:10:16] thread 3: 117888 hashes, 5.92 khash/s
[2018-04-23 20:10:16] thread 2: 99600 hashes, 5.00 khash/s
[2018-04-23 20:10:16] thread 0: 127320 hashes, 6.39 khash/s
[2018-04-23 20:10:59] LONGPOLL pushed new work
[2018-04-23 20:10:59] thread 0: 292392 hashes, 6.92 khash/s
[2018-04-23 20:10:59] thread 3: 276504 hashes, 6.54 khash/s
[2018-04-23 20:10:59] thread 1: 279792 hashes, 6.62 khash/s
[2018-04-23 20:10:59] thread 2: 272400 hashes, 6.44 khash/s
[2018-04-23 20:12:03] thread 0: 415032 hashes, 6.46 khash/s
[2018-04-23 20:12:04] thread 1: 397080 hashes, 6.05 khash/s
[2018-04-23 20:12:10] thread 3: 392424 hashes, 5.49 khash/s
[2018-04-23 20:12:13] thread 2: 386592 hashes, 5.22 khash/s
[2018-04-23 20:12:56] thread 2: 261072 hashes, 6.08 khash/s
[2018-04-23 20:12:57] thread 1: 339552 hashes, 6.45 khash/s
[2018-04-23 20:12:57] LONGPOLL pushed new work
[2018-04-23 20:12:57] accepted: 1/1 (100.00%), 24.48 khash/s (kawaii!!!)
[2018-04-23 20:12:57] thread 1: 192 hashes, 8.76 khash/s
[2018-04-23 20:12:57] thread 0: 365136 hashes, 6.77 khash/s
[2018-04-23 20:12:57] thread 2: 9600 hashes, 7.46 khash/s
[2018-04-23 20:12:57] thread 3: 265440 hashes, 5.68 khash/s
[2018-04-23 20:13:57] thread 0: 406104 hashes, 6.76 khash/s
[2018-04-23 20:13:59] thread 3: 340536 hashes, 5.45 khash/s
[2018-04-23 20:14:05] thread 3: 33072 hashes, 5.55 khash/s
[2018-04-23 20:14:05] LONGPOLL pushed new work
[2018-04-23 20:14:05] accepted: 2/2 (100.00%), 28.53 khash/s (kawaii!!!)
[2018-04-23 20:14:05] thread 2: 368472 hashes, 5.38 khash/s
[2018-04-23 20:14:05] thread 0: 64416 hashes, 7.56 khash/s
[2018-04-23 20:14:05] thread 1: 443304 hashes, 6.46 khash/s
[2018-04-23 20:14:24] thread 2: 111864 hashes, 5.94 khash/s
[2018-04-23 20:14:24] LONGPOLL pushed new work
[2018-04-23 20:14:24] accepted: 3/3 (100.00%), 25.51 khash/s (kawaii!!!)
[2018-04-23 20:14:24] thread 0: 130992 hashes, 6.95 khash/s
[2018-04-23 20:14:24] thread 1: 127728 hashes, 6.81 khash/s
[2018-04-23 20:14:24] thread 3: 103056 hashes, 5.45 khash/s
[2018-04-23 20:15:19] thread 3: 327288 hashes, 5.98 khash/s
[2018-04-23 20:15:24] thread 3: 29928 hashes, 6.61 khash/s
[2018-04-23 20:15:26] thread 0: 417072 hashes, 6.77 khash/s
[2018-04-23 20:15:31] thread 1: 408504 hashes, 6.09 khash/s
[2018-04-23 20:15:33] thread 2: 356280 hashes, 5.17 khash/s
[2018-04-23 20:15:53] LONGPOLL pushed new work
[2018-04-23 20:15:53] thread 2: 111240 hashes, 5.67 khash/s
[2018-04-23 20:15:53] thread 0: 196296 hashes, 7.27 khash/s
[2018-04-23 20:15:53] thread 3: 177936 hashes, 6.07 khash/s
[2018-04-23 20:15:53] thread 1: 137376 hashes, 6.38 khash/s
[2018-04-23 20:16:14] thread 3: 123912 hashes, 5.80 khash/s
[2018-04-23 20:16:14] LONGPOLL pushed new work
[2018-04-23 20:16:14] accepted: 4/4 (100.00%), 25.12 khash/s (kawaii!!!)
[2018-04-23 20:16:14] thread 0: 151200 hashes, 7.07 khash/s
[2018-04-23 20:16:14] thread 1: 137400 hashes, 6.43 khash/s
[2018-04-23 20:16:14] thread 2: 110328 hashes, 5.16 khash/s
[2018-04-23 20:16:59] thread 2: 258816 hashes, 5.82 khash/s
[2018-04-23 20:16:59] LONGPOLL pushed new work
[2018-04-23 20:16:59] accepted: 5/5 (100.00%), 25.13 khash/s (kawaii!!!)
[2018-04-23 20:16:59] thread 0: 304896 hashes, 6.85 khash/s
[2018-04-23 20:16:59] thread 2: 24 hashes, 0.80 khash/s
[2018-04-23 20:16:59] thread 1: 301512 hashes, 6.77 khash/s
[2018-04-23 20:16:59] thread 3: 280056 hashes, 6.29 khash/s
[2018-04-23 20:17:05] thread 3: 37464 hashes, 6.31 khash/s
[2018-04-23 20:17:05] LONGPOLL pushed new work
[2018-04-23 20:17:05] accepted: 6/6 (100.00%), 20.73 khash/s (kawaii!!!)
[2018-04-23 20:17:05] thread 1: 36672 hashes, 6.13 khash/s
[2018-04-23 20:17:05] thread 2: 34896 hashes, 5.83 khash/s
[2018-04-23 20:17:05] thread 0: 41640 hashes, 6.94 khash/s
```
