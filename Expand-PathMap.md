In NotifyChanged()

    char fileName[FuPath::k_MaxPath];
    strncpy(fileName, param->GetValue<const char *>(), FuPath::k_MaxPath);
    // expand path maps
    ScriptVal map;
    Document->GetCompPathMap(map);
    FuPath::MapPath(fileName, map);