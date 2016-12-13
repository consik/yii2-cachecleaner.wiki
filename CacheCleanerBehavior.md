## CacheCleanerBehavior class description

### Properties

1. ``` array $events = []``` - Associative array where key is event name, value(array|string|null) is a cache key(s) to delete
2. ``` string $cacheComponent = 'cache'``` - Name of the application cache component

### Public methods

1. ``` boolean deleteCache(string|array $key)``` - Deletes cache value(s)
2. ``` boolean flushCache()``` - Deletes all cache values