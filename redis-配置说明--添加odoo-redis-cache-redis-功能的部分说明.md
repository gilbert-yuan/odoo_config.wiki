由于要修改的模型比较底层，造成 只能在源码里面进行修改，这个时候odoo自带的读取config文件的model 还没有完全加载 并不能用（也可能是其他原因，猜测 是加载顺序的原因。），所以自己参照odoo配置文件部分的修改写了自己读取自己添加部分的配置文件的方法
```python
def get_redis_parmas():
config_index = sys.argv.index('-c')
if config_index >= 0 and config_index + 1 <= len(sys.argv):
import ConfigParser
p = ConfigParser.ConfigParser()
p.read(sys.argv[config_index + 1])
return dict(p.items('redis-server'))
return True
```
```config
[redis-server]
redis_host=127.0.0.1
redis_cache_db=3
redis_change_field_db=1
redis_session_db=0
redis_password=yuan
redis_port=6379
```