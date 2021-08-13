vagrant로 버추얼박스에 컨트롤노드와 쿠버노드를 구현

참고 : http://112.217.198.156:9000/CCCR-EDU/2021-FLFD/post/18

![스크린샷, 2021-08-13 09-49-04](https://user-images.githubusercontent.com/86943510/129288838-0942857c-df60-4bff-a405-0ad438ac394f.png)

처음 vagrant up을 하면 모든 노드가 한번에 생성되지 않고 컨트롤 노드만 생성된 후 멈춤.

![스크린샷, 2021-08-13 09-54-54](https://user-images.githubusercontent.com/86943510/129288867-aa407b58-50ac-430c-83d4-909c07819125.png)

이후 따로따로 노드별로 up을 하면 모두 정상적으로 작동됨.

![스크린샷, 2021-08-13 09-53-28](https://user-images.githubusercontent.com/86943510/129288858-85ada414-effa-41ba-8813-f79294a84b35.png)

SSH를 이용한 접속 확인.