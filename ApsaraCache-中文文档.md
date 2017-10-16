ApsaraCache 是基于Redis 4.0的分支开发的。我们在Redis的基础上做了大量的新功能和性能的优化。本次发布的代码包括对memcached协议的支持和短连接优化两个主要功能，其他新的功能会逐渐的开源出来。

ApsaraCache的目标
---------------
* 可以同时支持Redis和Memcached协议，从而实现对两种协议的支持。基于Redis实现Memcached，也赋予Memcached数据持久化和数据复制的能力。
* 提供超稳定，性能优异，功能更丰富的产品。

ApsaraCache开源计划
------------------
* 17年9月，开源：兼容Memcached协议，短连接优化.
* 17年11月，开源：弱网复制优化,持久化系统优化.
* 18年1月，开源：热升级优化,高可用探测优化

![](https://raw.githubusercontent.com/wiki/alibaba/ApsaraCache/IMG_0606.jpg)
