


**Queue->**
Queue Id(Unique)
BusinessBranchCategoryId(fk)
Queue Name "Hair Cut"
Int resource(2 hairstylist per queue)
WaitTime
NoOfTokens
IsClose

**Token->** TokenId, TokenValue,IsExpired


**STATUS->**
StatusId
StatusName
TokenStatus->
TokenID
StatusId
QueueToken->
QueueTokenId
QueueId
TokenId

**BusinessQueue**->
BusinessQueueId(key)
BranchCategoryId(composite key (fk))
QueueId(fk)

**Branch->**
BranchId
Business Id,
Latitude,
Longitude,
StreetId,
CityId,
StateId,
CountryId,
BranchName,
IsClose,
IsAddressChanged

BusinessBranchCategory->
BusinessBranchCategoryID,
Business Id,
BranchId,
CategoryId


**City**->
CityId
CityName

**Street**->
StreetId,
StreetName,

**State**->
StateId,
StateName

**Country**->
CountryId,
CountryName


**Category->**
CategoryId,
CategoryName
IsClose -> whether functional or not

**QueueCategory->**
QueueCategoryId,
QueueId,
CategoryId

**BranchCategory->**
BranchCategoryId(Key)(composite)
BranchId
CategoryId

**BusinessBranch->**
BusinessBranchId(CompositeKey)
BusinessId
BranchId

**BusinessCategory->**
BusinessCategoryId
BusinessCategoryName

**Business->**
BusinessId
BusinessCategoryId
BusinessName
NoOfCategories
NoOfQueues
NoOfResources
TotalNoOfTokensPerQueue
IsClose
TimeStamp Fields


1 BUSINESS belongs to a specific BUSINESS CATEGORY
1Business can have multiple BRANCH
1 BRANCH can have multiple CATEGORIES e.g. hoslital has different speciality
1 category can have 1 or n QUEUE
1 queue will have n TOKEN