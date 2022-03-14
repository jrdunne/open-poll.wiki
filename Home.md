# General Design

# # Features list

| Status | Feature |
|--------------|--------------|
| MVP | Create and vote in single select drop down poll |
| MVP | Create and vote in multi select drop down poll |
| MVP | Poll direct links |
| V1 | List public polls |
| V1 | public/private poll types |
| V1 | Poll expiration |


# # # 

# # Infrastructure
I have pretty much settled on azure functions + table storage.

# # # Compute
| Provider | Cost per  1k GB/s 100K Requests | per 1MM GB/s 100MM Requests | Comments | 
|--------------|-----------|------------|------------|
| Azure functions | free tier | 173 | Memory is the main cost, infinite scaling is excellent | 
| Azure Container Apps | free tier | 256 | Very interesting preview offering from Azure, Seems like an excellent container based Azure Functions | 

# # # Persistence
This is a learning exercise for very low cost web apps, so time/learning investment does not matter 

| Provider | Cost per 10GB/200k read/writes per month | Cost per 10TB/200MM read/writes per month | Comments | 
|--------------|-----------|------------|------------|
| Redis | lots (dedicated vms, not serverless options) |  | Not low cost, not truly persistent, fast, scalable | 
| Dynamo DB | 2.64 (0 free tier) | 2697 | Good free plan, low cost, scalable, requires AWS account | 
| Azure Table Storage | 0.46 | 468.0 | Super cheap, scalable, not great apis to use |
| Azure Postgres Flex server | 14.02 (1vCore) | 2189 (16vCore) | Real relational-database, limit scaling, probably too low spec for any real use |
| Azure serverless Sql Server | 1.67 (1vCore) | 9116 (16vCore hyperscale) | Real relational-db, very expensive scaling | 

# # # Azure Table Storage
Limits https://docs.microsoft.com/en-us/azure/storage/tables/storage-performance-checklist#capacity-and-transaction-targets
20,000 Entities per second

# # # UI
Azure static web sites, free, in azure
Cloud flare? 

# # # Security 
Key Management System, super cheap

# API Design
# # 


