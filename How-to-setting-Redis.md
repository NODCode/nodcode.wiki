**Install Redis on your computer:**

* wget http://download.redis.io/redis-stable.tar.gz
* tar xvzf redis-stable.tar.gz
* cd redis-stable
* make

**Start redis-server**
* redis-server /path for conf file if exist/

**Connect to redis server:**
* redis-cli -h /host/ -p /port/

_Additional link for linux confinguration:_
http://redis.io/topics/quickstart

**Write to redis db:**
* set test:1:string "my binary safe string"

**Read from redis db:**
* get test:1:string

**More commands for manupulate with redis db here:**
https://habrahabr.ru/post/204354/

**How to use redis with python (use redis 2.10.5 package):**
https://pypi.python.org/pypi/redis

### How to create redis replication:
Download this library and enjoy:)

https://github.com/ServiceStack/redis-config