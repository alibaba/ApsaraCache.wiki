1. Can one ApsaraCache instance support both Redis and Memcached protocol ?
--------------------
  No, one instance can only support one protocol and default is Redis protocol.
  
  
2. How can I use ApsaraCache for supporting Memcached protocol ?
-------------------------------------------
  First, add *protocol memcache* option to redis.conf, then start redis server, You can use ApsaraCache as a Memcached server, so easy. But for binary sasl, only *PLAIN* is supported.
  
  
3. When running in memcache mode, can ApsaraCache support data persist ?
------------------------------------------------

   Of course, You can use aof or rdb for data persistence, or you can shut persistence down.
