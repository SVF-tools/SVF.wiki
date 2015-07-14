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
There are two main kinds of PAGNode: **ValPN** represents a pointer, **ObjPN** represent an abstract object. **GepObjPN**, which is subclass of ObjPN, represent a field of an aggregate object. **GepValPN**, which is subclass of ValPN, represent an introduced dummy node for field sensitivity when handling external library calls (e.g., memcpy, where pointers (LLVM Values) point to the fields of an struct does not explicitly appear at the instruction). **RetNode** represents the unique return of a procedure, **VarargNode** denotes a variadic argument of a procedure.

####PAGEdge
We classify PAGEdge into the following categories:
* AddrPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  // at a memory allocation site (ValPN <-- ObjPN)
* CopyPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  // at a PHINode, CastInst or SelectInst (ValPN <-- ValPN)
* StorePE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // at a StoreInst (ValPN <-- ValPN)
* LoadPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // at a LoadInst (ValPN <-- ValPN)
* GepPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // at a GetElementPtrInst (ValPN <-- ValPN)
* CallPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // parameter passing from an actual parameter in a caller to a formal parameter in a callee (ValPN <-- ValPN)
* RetPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // from a RetNode in a callee to a return value at a call site in a caller (ValPN <-- ValPN)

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

All other instructions in LLVM are not handled, but they can also be translated into the basic edge types in PAG.




