## int ft_printf(const char *s, ...)

### 리턴
출력 된 문자의 수를 리턴
~~~c
ft_printf("HelloWorld!\n"); --> return 12
~~~
~~~c
ft_printf("%d\n", 12354); --> return 6 (숫자 5자, \n 1자)
~~~