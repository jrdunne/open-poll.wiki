General Design
* API
  * .net 6
  * Azure Function
    * Good free plan, cheap scaling
    * API is not very portable


| Provider | Cost per  100k GB/s 100K Requests | per 100MM GB/s 100MM Requests | Comments | 
|--------------|-----------|------------|------------|
| Azure functions | 

* Persistence
  * Ideally low cost, easily scalable
  * This is a learning exercise for very low cost web apps, so time/learning investment does not matter 

| Provider | Cost per 10GB/200k read/writes per month | Cost per 10TB/200MM read/writes per month | Comments | 
|--------------|-----------|------------|------------|
| Redis | lots (dedicated vms, not serverless options) |  | Not low cost, not truly persistent, fast, scalable | 
| Dynamo DB | 2.64 (0 free tier) | 2697 | Good free plan, low cost, scalable, requires AWS account | 
| Azure Table Storage | 0.46 | 468.0 | Super cheap, scalable, not great apis to use |
| Azure Postgres Flex server | 14.02 (1vCore) | 2189 (16vCore) | Real relational-database, limit scaling, probably too low spec for any real use |
| Azure serverless Sql Server | 1.67 (1vCore) | 9116 (16vCore hyperscale) | Real relational-db, very expensive scaling | 


