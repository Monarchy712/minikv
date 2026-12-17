# minikv design (v0.1)

## GOAL : 
To create a key-value storage in-memory only, and not storing on disk.

## COMMANDS AND REPLIES :
|Command|Reply|Version|
|---|---|---| 
|SET key value|OK|v0.1|
|GET key| the value, or nil|v0.1|
|DEL key|1 if deleted, 0 if absent|v0.1|
|EXISTS key|1 or 0|v0.1|
|DBSIZE|number of keys|v0.1|
|unknown command|ERR unknown command 'FOO'|v0.1|
|wrong arg count|ERR wrong number of arguments for 'SET'|v0.1|

## DATA STRUCTURES : 
We use unordered_map(string, string) because avg. lookup is O(1), and we dont require keys in sorted order.

## OUT OF SCOPE : 
Saving to disk, network, handling multiple users.

## TEST PLAN : 
- [ ] SET then GET returns the value
- [ ] GET of a missing key returns not found
- [ ] SET twice overwrites
- [ ] DEL of an existing key returns true, then GET finds nothing
- [ ] DEL of a missing key returns false
- [ ] EXISTS before and after SET and DEL
- [ ] size after 3 SETs, an overwrite and a DEL is 2
- [ ] Empty value is stored and returned as empty, not as missing
- [ ] A 1 MB value round-trips
- [ ] 10,000 keys all come back correctly
- [ ] Parser: SET a b c gives value b c
- [ ] Parser: lowercase command works
- [ ] Parser: extra spaces between words are ignored
- [ ] Parser: SET with only a key gives the wrong-arguments error
- [ ] Parser: unknown command gives the unknown-command error