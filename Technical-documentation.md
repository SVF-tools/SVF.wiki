This documentation describes the detailed internal working of SVF including Memory Model, Pointer Analysis, and Value-Flow Construction based on its [design](https://github.com/unsw-corg/SVF/wiki/SVF-Design#svf-design)

##MemoryModel
SVF parses the LLVM bit code and creates its internal symbol table information for pointer analysis.
There are two main kinds of symbols: **ValSym** represent the [LLVM Value](http://llvm.org/docs/doxygen/html/classllvm_1_1Value.html); and **ObjSym** represents abstract memory object.
Some objects are labelled specially. For example, symbols may not be determined statically are labeled with **BlackHole** e.g., [UndefValue](http://llvm.org/docs/doxygen/html/classllvm_1_1UndefValue.html) in LLVM. Constant objects are labeled with **ConstantObj**.

###Abstract Memory Object
Every abstract memory object (**MemObj**) is parsed at a memory allocation site including procedure, global, stack, heap, static objects. Each object has its own type information recorded in **ObjTypeInfo**. An object with struct type (**StInfo**) is modelled with all its field information (**FieldInfo**) including offset and type of each field. Nested structs are flattened. Array of structs are modelled with stride information.

###Program Assignment Graph (PAG)
SVF transforms LLVM instructions into a graph representation **PAG**. Each node (**PAGNode**) on it represents a pointer, and each edge (**PAGEdge**) represents a constraint between two pointers.

#### PAGNode
![PAGNode](https://github.com/unsw-corg/SVF/blob/gh-pages/images/pagnode.png)

There are two main kinds of PAGNode: **ValPN** represents a pointer, **ObjPN** represent an abstract object. **GepObjPN**, which is subclass of ObjPN, represent a field of an aggregate object. **GepValPN**, which is subclass of ValPN, represent an introduced dummy node for field sensitivity when handling external library calls (e.g., memcpy, where pointers (LLVM Values) point to the fields of an struct does not explicitly appear at the instruction). **RetNode** represents the unique return of a procedure, **VarargNode** denotes a variadic argument of a procedure.

####PAGEdge
![PAGEdge](https://github.com/unsw-corg/SVF/blob/gh-pages/images/pagedge.png)

We classify PAGEdge into the following categories:
* AddrPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  // at a memory allocation site (ValPN <-- ObjPN)
* CopyPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  // at a PHINode, CastInst or SelectInst (ValPN <-- ValPN)
* StorePE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // at a StoreInst (ValPN <-- ValPN)
* LoadPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // at a LoadInst (ValPN <-- ValPN)
* GepPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // at a GetElementPtrInst (ValPN <-- ValPN)
* CallPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // from an actual to a formal parameter (ValPN <-- ValPN)
* RetPE &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; // from a RetNode to a return value at a call site (ValPN <-- ValPN)

####PAGBuilder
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

All the other instructions in LLVM are not handled, but they can also be translated into the basic edge types in PAG.

###Constraint Graph
Constraint Graph (**ConstraintGraph**) is a copy of PAG for inclusion-based pointer analysis. As PAG is the basic graph for all analyses in SVF, its edge is fixed, but edges of ConstraintGraph can be changed during constraint resolution.


##Pointer Analysis
![PointerAnalysis](https://github.com/unsw-corg/SVF/blob/gh-pages/images/pt.png)

**PointerAnalysis** is the root class for all implementations. To implement different pointer analysis algorithms, a user can choose different implementations based on different points-to data structures. For example Flow-sensitive and flow-insensitive pointer analysis can choose **BVDataPTAImpl** as base class, which uses bit vector as its core data structure to map a pointer to its points-to set. For Context- and path-sensitive analysis which requires a context or path condition as a qualifier before each pointer, **CondPTAImpl** can be a good choice for their implementations. CondPTAImpl maps a condition variable to its points-to set.

Every pointer analysis implementation operates on a graph representation with a solver for resolving constraints.
For example, an Andersen’s analysis can be easily written by choosing a proper solver for deriving transitive closure rules on an inclusion-based constraint graph (ConsG). Similarly, a flow-sensitive analysis can be implemented by following flow-sensitive strong/weak updates rules with a points-to propagation solver on the sparse value-flow graph (VFG).

