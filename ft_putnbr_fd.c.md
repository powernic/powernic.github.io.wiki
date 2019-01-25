```
#include <unistd.h>

void	ft_putnbr_fd(int n, int fd )
{
    char	out;
    out = 0;
    short int sign = 1;
    if (n < 0)
    {
        sign = -1;
        write(fd, "-", 1);
    }
    if( n > 9 || n < -9){
        ft_putnbr_fd(sign * (n / 10), fd);
    }

    out = sign * (n % 10) + '0';
    write(fd, &out, 1);
}

int	main(void)
{
    int a;

    a = -2147483648;
    ft_putnbr_fd(a, 1);
}
```