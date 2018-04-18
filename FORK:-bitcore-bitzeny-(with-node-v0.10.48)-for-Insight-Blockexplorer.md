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

일단 빌드 성공 [OK]

# 매직 넘버 수정

`./networks.js`   
`magic: hex('daa5bef9'),`

안즈코인 매직넘버

> 메인넷:		시마무라 우즈키
> 159	pchMessageStart[0] = 0x9f
> 38	pchMessageStart[1] = 0x26
> 59	pchMessageStart[2] = 0x3b
> 84	pchMessageStart[3] = 0x54

> 테넷:		혼다 미오
> 161	pchMessageStart[0] = 0xa1
> 84	pchMessageStart[1] = 0x54
> 58	pchMessageStart[2] = 0x3a
> 87	pchMessageStart[3] = 0x57

> 렉테스트: 	시부야 린 
> 165	pchMessageStart[0] = 0xa5
> 80	pchMessageStart[1] = 0x50
> 56	pchMessageStart[2] = 0x38
> 81	pchMessageStart[3] = 0x51

즉 메인넷은 `9f263b54` 다음과 같다.  
`magic: hex('9f263b54'),`

# 어드레스버젼

`./networks.js`
`addressVersion: 81,`

이것을 48(라코) 로 바꾼다.

# 해시 바꾸기: 비트제니 >> 안즈코인  
  
제네시스  
`BD3BE3716492DCE0CDEBF1B5D9D6E41A0D397F0FED7F8CEAF190936BB34CCCAB`  
뒤집기  
`ABCC4CB36B9390F1EA8C7FED0F7F390D1AE4D6D9B5F1EBCDE0DC926471E33BBD`  

머클루트  
`558B83412B6D2A258FC0A3BBAE504FF33AC2DD301DE6466A72A8F412866D6FAF`  
뒤집기  
`AF6F6D8612F4A8726A46E61D30DDC23AF34F50AEBBA3C08F252A6D2B41838B55`  

