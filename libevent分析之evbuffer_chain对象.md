
## evbuffer_chain对象
evbuffer_chain对象用于管理一块buffer空间。多个evbuffer_chain对象组成一个buffer链表，而这个链表头就是evbuffer

### 成员变量
```c
struct evbuffer_chain {
    struct evbuffer_chain *next; //单向链表
    size_t buffer_len; //buffer长度
    ev_misalign_t misalign; //用作align对齐的字节数。buffer前面留出部分空闲区域，一般misalign=0
    size_t off; //当前buffer可读可写的offset，初始off=0， off的大小实际上等于buffer里面的内容大小
    unsigned flags; //指示evbuffer_chain的用途
    int refcnt; //引用计数
    unsigned char *buffer; //buffer
};
//缓冲区标志，用于指示用途！！
#define EVBUFFER_FILESEGMENT    0x0001  /**< A chain used for a file segment */
#define EVBUFFER_SENDFILE    0x0002    /**< a chain used with sendfile */
#define EVBUFFER_REFERENCE    0x0004    /**< a chain with a mem reference */
#define EVBUFFER_IMMUTABLE    0x0008    /**< read-only chain */
    /** a chain that mustn't be reallocated or freed, or have its contents
     * memmoved, until the chain is un-pinned. */
#define EVBUFFER_MEM_PINNED_R    0x0010
#define EVBUFFER_MEM_PINNED_W    0x0020
#define EVBUFFER_MEM_PINNED_ANY (EVBUFFER_MEM_PINNED_R|EVBUFFER_MEM_PINNED_W)
    /** a chain that should be freed, but can't be freed until it is
     * un-pinned. */
#define EVBUFFER_DANGLING    0x0040
    /** a chain that is a referenced copy of another chain */
#define EVBUFFER_MULTICAST    0x0080

```

### 行为

#### evbuffer_chain对象创建
```c
static struct evbuffer_chain *
evbuffer_chain_new(size_t size)
```
要点：
* 一次内存申请操作，struct evbuffer_chain空间和buffer是属于一块空间
* refcnt初始化为1
* 最少分配MIN_BUFFER_SIZE大小

#### evbuffer_chain对象释放
```c
static inline void
evbuffer_chain_free(struct evbuffer_chain *chain)
```
要点：
* refcnt减为0时才会被释放
* 通过flags实现一种多态机制，chain可能是EVBUFFER_REFERENCE、EVBUFFER_FILESEGMENT、EVBUFFER_MULTICAST类型的，需要先调用它们自己的free接口。

### EVBUFFER_REFERENCE类型的evbuffer_chain对象
参考evbuffer_add_reference，evbuffer_chain对象指向一块已经存在的内存。

### EVBUFFER_SENDFILE类型的evbuffer_chain对象
参考evbuffer_add_file，evbuffer_chain对象指向一个文件

### EVBUFFER_MMAP类型的evbuffer_chain对象

### EVBUFFER_FILESEGMENT类型的evbuffer_chain对象
参考evbuffer_file_segment_new
### EVBUFFER_MULTICAST类型的evbuffer_chain对象