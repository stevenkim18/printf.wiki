# 문자열 관리
## flag, width
* '-'만 처리, 0은 에러 처리
~~~c
ft_printf("%-s", "HelloWorld"); --> HelloWorld
ft_printf("%13s", "HelloWorld"); --> ___HelloWorld (3칸 공백)
ft_printf("%-13s", "HelloWorld"); --> HelloWorld___ (3칸 공백)
~~~
## precision
* '.'만 있을 때 아무것도 출력 안함.
* 점 뒤에 숫자 만큼 출력
~~~c
ft_printf("%.s", "HelloWorld"); --> "" 
ft_printf("%.3s", "HelloWorld"); --> Hel
ft_printf("%.13s", "HelloWorld"); --> HelloWorld
~~~
## width, precision이 같이 있을 때
