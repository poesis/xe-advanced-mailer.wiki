이 문제는 PHP가 시스템의 루트 인증서를 인식하지 못하면서 발생되는 문제입니다. [이 링크](http://curl.haxx.se/ca/cacert.pem) 에서 `cacert.pem` 파일을 받아, php 바이너리가 접근할 수 있는 곳으로 옮깁니다.

`php.ini` 파일에서 `curl.cainfo` 설정을 찾은 뒤, `curl.cainfo = "경로/cacert.pem"` 처럼 설정후 웹서버를 재시작해주면 문제가 해결됩니다.

[출처](https://laracasts.com/discuss/channels/general-discussion/curl-error-60-ssl-certificate-problem-unable-to-get-local-issuer-certificate/replies/37017)