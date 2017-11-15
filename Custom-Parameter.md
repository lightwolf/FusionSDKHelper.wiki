Have a look at Number.h in the SDK for a simple example. 
 
You'll also want to use a unique ID string to identify the new parameter type, then use that with `LINKID_DataType` when calling `AddInput()` & `AddOutput()`. Inputs can only be connected to an Output of the same DataType, and you can pass your parameters over those connections like any other parameter.
 
Use the DataType ID in your Parameter's FuRegisterClass call:
 
    FuRegisterClass("MyDataType", CT_Parameter)
        TAG_DONE);
 
If you need to store your custom data in a comp, you can optionally override `Save()` to store it in the `ScriptVal` table passed to you, and load it from the constructor.

    #define CLSID_DataType_KrokodoveShape "KomkomDoorn.KD_ShapeParameter"
    class KShapeParameter: public Parameter
    {
        FuDeclareClass(MW_Parameter, Parameter); // declare ClassID static member, etc.
    public:
        KShapeGroup *ShapeGroup;
        KShapeParameter(const Registry *reg, const ScriptVal &table, const TagList &tags);
        bool Save(ScriptVal &table, const TagList &tags);
        KShapeParameter(KShapeParameter &param);
        KShapeParameter(KShapeGroup *shapegroup, bool copy = TRUE);
        virtual ~KShapeParameter();
        virtual Parameter *Copy();
        virtual Parameter *InterpolateWith(double weight, Parameter *rightvalue, TagList *tags = NULL);
    };

Then you need to register it

    FuRegisterClass(CLSID_DataType_KrokodoveShape, CT_Parameter)
        TAG_DONE);

And now you can create tools with its primary/main input (and/or output) set to

     LINKID_DataType, CLSID_DataType_KrokodoveShape