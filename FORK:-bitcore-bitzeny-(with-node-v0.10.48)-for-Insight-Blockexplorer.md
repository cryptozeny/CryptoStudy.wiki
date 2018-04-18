# 포크
`$ git clone https://github.com/cryptozeny/bitcore-bitzeny.git`  
`$ cd bitcore-bitzeny`  

# 프로토콜 버젼 변경

`$ git grep 'static const int PROTOCOL_VERSION ='`
> src/version.h:static const int PROTOCOL_VERSION = 70015;

litecoin-0.15.1 버젼은 70015 이므로 고친다. [OK]

# 알고리즘 변경

>`lib/Block.js`  
>`Block.prototype.calcHash = function calcHash() {`    
>  `var header = this.getHeader();`  
>  
>  `return bitzeny_yescrypt.hash(header);`  
>`};`  

이곳을 scrypt로 변경한다.

> Block.prototype.calcHash = function calcHash() {  
>   var header = this.getHeader();  
>  
>   // return bitzeny_yescrypt.hash(header);  
>   `return util.scrypt(header);`  
> };  

일단 빌드 성공