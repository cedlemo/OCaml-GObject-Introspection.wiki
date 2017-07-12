## Progress

### Finished

* GIRepository — GObject Introspection repository manager
* GIBaseInfo — Base struct for all GITypelib structs
* GIFunctionInfo — Struct representing a function
* GIStructInfo — Struct representing a C structure
* GIFieldInfo — Struct representing a struct or union field
* GIUnionInfo — Struct representing a union.
* GIEnumInfo — Structs representing an enumeration and its values
* GIValueInfo — Struct representing a value
* GICallableInfo — Struct representing a callable
* GIArgInfo — Struct representing an argument
* GITypeInfo — Struct representing a type
* GIConstantInfo — Struct representing a constant
* GIObjectInfo — Struct representing a GObject
* GIInterfaceInfo — Struct representing a GInterface
* GIPropertyInfo — Struct representing a property
* GISignalInfo — Struct representing a signal
* GIVFuncInfo — Struct representing a virtual function
* GIRegisteredTypeInfo — Struct representing a struct with a GType

### Remains

*  GICallbackInfo — Struct representing a callback (no C API for now).

## Implementation details

GObjectIntrospection Info Structures hierarchy and type coercion functions

    GIBaseInfo
      +----GIArgInfo
      +----GICallableInfo
            +----GIFunctionInfo
            +----GISignalInfo
            +----GIVFuncInfo
      +----GIConstantInfo
      +----GIFieldInfo
      +----GIPropertyInfo
      +----GIRegisteredTypeInfo
            +----GIEnumInfo
            +----GIInterfaceInfo
            +----GIObjectInfo
            +----GIStructInfo
            +----GIUnionInfo
      +----GITypeInfo

This hierarchy determines the need to cast structures. For example `GIArgInfo` needs only to be casted to `GIBaseInfo`.

`GIFunctionInfo` needs to be casted to `GICallableInfo` and to `GIBaseInfo`.

So each module will (except GIBaseInfo), have functions for type coercion like:

    GIArgInfo.to_baseinfo
    GIArgInfo.from_baseinfo
    GIFunctionInfo.to_baseinfo
    GIFunctionInfo.from_baseinfo
    GIFunctionInfo.to_callableinfo
    GIFunctionInfo.from_callableinfo