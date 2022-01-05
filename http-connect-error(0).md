안녕하세요 이니시스 기술지원입니다. 

상점아이디(dmsc000000) 거래 내역 확인 시,   2021-11-22 이후로 PC(웹표준) 결제 이력이 확인되지 않습니다. 
해당 일시 혹은 이후에 상점측 서버 환경에 변경점은 없었는지 우선 체크가 필요합니다. 

추가 전달주신 URL 에서 결제 테스트 진행 시 확인된 내용 전달드립니다. 

https://dmsc.co.kr/shop/inicis/inistdpay_return.php
Http Connect Error Connection failed (0) Http Connect Error (오류코드:0)Http Connect Error Connection failed (0) Http Connect Error (오류코드:0)

상기 오류가 확인되었으며, 상세 구간으로 보면 다음과 같습니다. 

1. 이니시스 결제창 완료 
2. 상점측 리턴페이지(https://dmsc.co.kr/shop/inicis/inistdpay_return.php) 에서 인증결과 수신
3. 동일 페이지 -> 이니시스 서버로 승인요청(http 통신) 시 '연결 실패'

결론적으로,  [ 상점측 서버페이지 -> 이니시스 서버 ] 로의 http 통신 요청이 정상적으로 이루어지지 않았을 때 발생되는 오류입니다. 

이에 따라, 확인되어야 할 부분은 다음과 같습니다. 

1. 상점측 서버 방화벽 설정 체크
방화벽 설정 부분에 443 포트(https) 아웃바운드(OUTBOUND) 제한 설정이 되어있는지 체크 부탁드립니다. 
제한된 부분이 있다면 아래 내용 참고하셔서 아웃바운드 방화벽 제한 허용 설정을 해주셔야 합니다. 

- https://manual.inicis.com/stdpay/std-info.php#firewall


2. PHP 서버일 경우 추가 확인
상점 사이트 환경 확인 시 PHP 로 확인됩니다. 이와 같을 경우, 아래 옵션 허용이 되어 있어야 합니다. 

enable_sockets, with-openssl

PHP 5.6 이상인 경우 다음 링크 참고 : 
https://www.enteroa.com/2016/06/01/php-5-6%EC%9D%B4%EC%83%81-fsockopen-%EB%AC%B8%EC%A0%9C/

감사합니다. 


