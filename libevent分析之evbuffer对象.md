## libevent分析之evbuffer对象

### 关键成员变量
```c
struct evbuffer {
//evbuffer包含一个evbuffer_chain链表，数据都是存储在各个evbuffer_chain中，
//evbuffer有三个指针：first，last和last_with_datap，分别
//指向evbuffer_chain列表的第一个元素，最后一个元素，以及有数据的最后一个元素；
    struct evbuffer_chain *first;
    struct evbuffer_chain *last;
    struct evbuffer_chain **last_with_datap;
//几个字节计数变量
    size_t total_len;
    size_t n_add_for_cb;
    size_t n_del_for_cb;
//锁支持
#ifndef EVENT__DISABLE_THREAD_SUPPORT
    /** A lock used to mediate access to this buffer. */
    void *lock;
#endif
    unsigned own_lock : 1;
//冻结链表头部和尾部标志，即是否允许改变头或尾
    unsigned freeze_start : 1;
    unsigned freeze_end : 1;

//延迟回调
    unsigned deferred_cbs : 1; 
    struct event_base *cb_queue;
    struct event_callback deferred;
    LIST_HEAD(evbuffer_cb_queue, evbuffer_cb_entry) callbacks;

//指向父结点bufferevent
    struct bufferevent *parent;
};
```
### 关键行为
* evbuffer_new & evbuffer_free
* evbuffer_add_xxx & evbuffer_remove  用于app的写入和读取
* evbuffer_read & evbuffer_write  用于套接字的读写
* evbuffer_reserve_space & evbuffer_commit_space