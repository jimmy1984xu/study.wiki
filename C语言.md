
## printf开启关闭调试宏
```
#if 1
#define SC_SSL_PRINT(format,...)\
    printf("FUN: %s, LINE: %d: " format "\n", __FUNCTION__, __LINE__, ##__VA_ARGS__)
#else
#define SC_SSL_PRINT(x)
#endif
```
