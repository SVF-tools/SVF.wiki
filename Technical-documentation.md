This documentation describes the detailed internal working of SVF including Memory Model, Pointer Analysis, and Value-Flow Construction based on its [design](https://github.com/unsw-corg/SVF/wiki/SVF-Design#svf-design)

##MemoryModel
SVF parses the LLVM bit code and creates its internal symbol table information for pointer analysis.
There are two main kinds of symbols: **ValSym** represent the [LLVM Value](http://llvm.org/docs/doxygen/html/classllvm_1_1Value.html); and **ObjSym** represents abstract memory object.
Some objects are labelled specially. For example, symbols may not be determined statically are labeled with **BlackHole** e.g., [UndefValue](http://llvm.org/docs/doxygen/html/classllvm_1_1UndefValue.html) in LLVM. Constant objects are labeled with **ConstantObj**.

###Abstract Memory Object
Every abstract memory object (**MemObj**) is parsed at a memory allocation site including procedure, global, stack, heap, static objects. Each object has its own type information recorded in **ObjTypeInfo**. An object with struct type (**StInfo**) is modelled with all its field information (**FieldInfo**) including offset and type of each field. Nested structs are flattened. Array of structs are modelled with stride information.

###Program Assignment Graph
SVF transforms LLVM instructions into a graph representation **PAG**. Each node (**PAGNode**) on it represents a pointer, and each edge (**PAGEdge**) represents a constraint between two pointers.

#### PAGNode
There are two main kinds of PAGNode: **ValPN** represents a pointer, **ObjPN** represent an abstract object. **GepObjPN**, which is subclass of ObjPN, represent a field of an aggregate object. **GepValPN**, which is subclass of ValPN, represent an introduced dummy node for field sensitivity when handling external library calls (e.g., memcpy), where pointers (LLVM Values) point to the fields of an struct are not explicitly at the instruction.

We classify each node into nine kinds:
* ValNode &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    //  a pointer
* ObjNode &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    //  a object
* GepValNode &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; //  a pointer points to a field
* GepObjNode &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; //  a field of an object
* FIObjNode
* RetNode  []
* VarargNode
* DummyValNode
* DummyObjNode

PAG is built using **PAGBuilder** by handling the following LLVM instructions and expressions:
* AllocaInst
* PHINode
* StoreInst
* LoadInst
* GetElementPtrInst
* CallInst
* InvokeInst
* ReturnInst
* CastInst
* SelectInst
* IntToPtrInst
* ExtractValueInst
* ConstantExpr
* GlobalValue

We didn't handle some instructions in LLVM, but they can all be translated into the basic edge types in PAG.





