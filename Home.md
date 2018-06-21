**一、组件简介**
MDEasyCache是为了实现解决小影App文件缓存的解决方案，它在业务中可以替代原来数据库缓存策略，它可以同时对图片和普通的对象进行缓存，属于一款轻量级、易使用、扩展性好的一款组件，详细wiki地址：https://blog.csdn.net/lizitao/article/details/80765123

**二、接入说明**
1、文件的缓存，方法如下：
- (void)setObject:(id<NSCoding>)object forKey:(NSString *)key;
- (void)setObject:(id<NSCoding>)object forKey:(NSString *)key completion:(void(^)(MDEasyCacheConfig *config))completion;
其中object须为严格遵守NSCoding协议的对象，包括显式遵循NSCoding协议，实现如下两个方法；
- (id)initWithCoder:(NSCoder *)aDecoder;
- (void)encodeWithCoder:(NSCoder *)aCoder;
第二个方法，有个completion回调，如果想获取文件存储的url等信息，可以实现此block；

2、文件缓存的读取，方法如下：
- (id)objectForKey:(NSString *)key;
- (id)objectForKey:(NSString *)key completion:(void (^)(MDEasyCacheConfig *config))completion;

3、删除指定key的缓存的操作：方法如下：
- (void)removeObjectForKey:(NSString *)key;

4、清除内存缓存，方法如下
- (void)clearMemory;
此操作会将所有内存缓存清空，下次读取时，会直接访问磁盘文件缓存；

5、清除磁盘缓存，方法如下：
- (void)clearDisk;
此操作会清除所有的磁盘缓存文件，业务上层慎用；

6、注意事项
（1）XYEasyCache是一个线程安全的缓存操作；
（2）如果你存储的对象不是严格遵循NSCoding协议，将不会进行任何存储操作，因为内部有比较严格的判断；
（3）key值上层保证唯一，XYEasyCache内部严格根据key值来存储，包括图片，相同的key值下次存储会覆盖之前的cache；
（4）在收到内存MemoryWarning事件和进入后台DidEnterBackground事件时，会执行clearMemory操作；
