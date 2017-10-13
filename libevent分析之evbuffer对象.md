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
#### 多种类型的evbuffer_add接口
* evbuffer_add(struct evbuffer *buf, const void *data_in, size_t datlen)
* evbuffer_add_vprintf(struct evbuffer *buf, const char *fmt, va_list ap)
* evbuffer_add_printf(struct evbuffer *buf, const char *fmt, ...)
* evbuffer_add_reference(struct evbuffer *outbuf,
    const void *data, size_t datlen,
    evbuffer_ref_cleanup_cb cleanupfn, void *extra)
* evbuffer_add_file_segment(struct evbuffer *buf,
    struct evbuffer_file_segment *seg, ev_off_t offset, ev_off_t length)
* evbuffer_add_file(struct evbuffer *buf, int fd, ev_off_t offset, ev_off_t length)

