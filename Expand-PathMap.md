In NotifyChanged()

```C++
char fileName[FuPath::k_MaxPath+1];
strncpy(fileName, param->GetValue<const char *>(), FuPath::k_MaxPath);
// expand path maps
ScriptVal map;
Document->GetCompPathMap(map);
FuPath::MapPath(fileName, map);
```