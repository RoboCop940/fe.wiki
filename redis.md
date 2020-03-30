redis
Redis（Remote Dictionary Server )，即远程字典服务，是一个开源的使用ANSI C语言编写、支持网络、可基于内存亦可持久化的日志型、Key-Value数据库，并提供多种语言的API。从2010年3月15日起，Redis的开发工作由VMware主持。从2013年5月开始，Redis的开发由Pivotal赞助。


https://www.npmjs.com/package/redis

`
const redis = require('redis');
const bluebird = require('bluebird');
bluebird.promisifyAll(redis.RedisClient.prototype); // 可以用await方式
bluebird.promisifyAll(redis.Multi.prototype);

const client = redis.createClient(redisConfig = {
  host: '',
  port: '',
  password: '',
  db: '',
  retry_strategy (options) {} // 重连 超时
});
 
client.on("error", function(error) {
  console.error(error);
});
client.on("connect", function(error) {
  console.error(connect);
});
client.on("ready", function(error) {
  console.error(ready);
});
client.on("reconnecting", function(error) {
  console.error(reconnecting);
});
client.on("end", function(error) {
  console.error(end);
});
 
client.set("key", "value", redis.print);
client.get("key", redis.print);
client.expire(key, 1000); // 过期设置
`
