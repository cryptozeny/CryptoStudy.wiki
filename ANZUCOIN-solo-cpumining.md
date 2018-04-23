coind 실행
```
$ ./src/qt/litecoin-qt -addnode=198.13.46.197 -addnode=163.44.174.213 -port=9333 -rpcport=9332 -gen=1 -4way=1 -server=1 -rpcuser=user -rpcpassword=pass
```

cpuminer
```
$ ./minerd -a scrypt -o localhost:9332 -t 4 -u user -p pass --coinbase-addr=LW2d5h3JBgg8GT5n67VHfp75rEbsBhDiBn
```