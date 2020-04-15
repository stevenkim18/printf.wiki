# 정수 관리
## 기본
* 숫자가 음수 일떄는 마이너스까지 출력되니 떄문에 리턴 값이 1 증가
~~~
ft_printf("%d", 1); --> return 1
ft_printf("%d", -1); --> return 2
~~~

## width and '-'
* 마이너스(음수)도 하나의 자리수로 인식
~~~
ft_printf("%3d", 0); --> "__0", return 3
ft_printf("%2d", 32434); --> "32434", return 5
ft_printf("%4d", -2331); --> "-2331", return 5
ft_printf("%7d", -2331); --> "__-2331", return 7
~~~

## width and zero
* 마이너스(음수)도 하나의 자리수로 인식
~~~
ft_printf("%09d", -1234567); --> "_-1234567", return 9
~~~

## precision
* 마이너스(음수)는 자리수로 인식 안함.
~~~
ft_printf("%.9d", -1234567); --> "-001234567", return 10
~~~

## 경우의 수
### 변수
* width
* precision
* numlen
### 예시
* precision > numlen, width > precision
~~~
ft_printf("%7.4d", 12); --> "___0012", return 7
~~~