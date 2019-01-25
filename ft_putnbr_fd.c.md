```
#include <unistd.h>

void	ft_putnbr_fd(int n, int fd )
{
    char	out;
    out = 0;
    short int isNegative = 0;
    if (n < 0)
    {
        isNegative = 1;
        write(fd, "-", 1);
    }
    if(n>9 || isNegative && n < -9){
        if(isNegative) {
            ft_putnbr_fd(-(n / 10), fd);
        }else {
            ft_putnbr_fd((n / 10), fd);
        }
    }

    if(isNegative){
        out = - (n % 10) + '0';
    }else{
        out = n % 10 + '0';
    }
    write(fd, &out, 1);
}

int	main(void)
{
    int a;

    a = -2147483648;
    ft_putnbr_fd(a, 1);
}
```