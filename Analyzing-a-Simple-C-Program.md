##An Example
We use an example to go through each component of SVF (1) [Memory Model](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#memorymodel) including [PAG](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#program-assignment-graph-pag), [Constraint Graph](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#constraint-graph) (2) [pointer analysis](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#pointer-analysis) including both flow-insensitive and flow-sensitive analysis and (3) Memory SSA (Value-Flow) Construction 

###C Code
```
void swap(char **p, char **q){
  char* t = *p; 
       *p = *q; 
       *q = t;
}
int main(){
      char a1, b1; 
      char *a = &a1;
      char *b = &b1;
      swap(&a,&b);
}
```

###LLVM IR after _mem2Reg_ option is applied
```
clang -c -emit-llvm swap.c -o swap.bc
opt -mem2reg swap.bc -o swap.opt
```
```
define void @swap(i8** %p, i8** %q) #0 {
entry:
  %0 = load i8** %p, align 8
  %1 = load i8** %q, align 8
  store i8* %1, i8** %p, align 8
  store i8* %0, i8** %q, align 8
  ret void
}
define i32 @main() #0 {
entry:
  %a1 = alloca i8, align 1
  %b1 = alloca i8, align 1
  %a = alloca i8*, align 8
  %b = alloca i8*, align 8
  store i8* %a1, i8** %a, align 8
  store i8* %b1, i8** %b, align 8
  call void @swap(i8** %a, i8** %b) 
  ret i32 0
}
```

###PAG
```
wpa -nander -dump-pag swap.opt
```
![PAG](https://github.com/unsw-corg/SVF/blob/gh-pages/images/PAG.png)

As shown in the above figure, A node in PAG denotes either a pointer or an abstract memory object. A circle node represents a pointer ([ValPN](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#pagnode)) while a octagon node represents an abstract memory object ([ObjPN](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#pagnode)).

A edge between two nodes denotes the constraints. Green edge represents a memory allocation ([AddrPE](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#pagedge)); Blue edge represents a store ([StorePE](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#pagedge)); Red edge represents load ([LoadPE](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#pagedge)); Dotted black edge represent parameter passing ([CallPE](https://github.com/unsw-corg/SVF/wiki/Technical-documentation#pagedge))   


###ConstraintGraph
Constraint Graph is used for Andersen's flow-insensitive analysis. The the following rules shows an naive way of resolving constraints for inclusion-based pointer analysis:

![andersen](https://github.com/unsw-corg/SVF/blob/gh-pages/images/andersen.png)

The final constraint graph after resolving Andersen's analysis is:

![consG](https://github.com/unsw-corg/SVF/blob/gh-pages/images/consG.png)


###Andersen's Points-to Result
```
wpa -ander -print-pts swap.opt

NodeID 4 		PointsTo: { 5 }


NodeID 7 		PointsTo: { 22 }


NodeID 8 		PointsTo: { 24 }


NodeID 9 		PointsTo: { 18 20 }


NodeID 10 		PointsTo: { 18 20 }


NodeID 14 		PointsTo: { 15 }


NodeID 17 		PointsTo: { 18 }


NodeID 19 		PointsTo: { 20 }


NodeID 21 		PointsTo: { 22 }


NodeID 23 		PointsTo: { 24 }
```

###Flow-Sensitive Points-to Result
```
wpa -fspta -print-pts swap.opt

NodeID 4 		PointsTo: { 5 }


NodeID 7 		PointsTo: { 22 }


NodeID 8 		PointsTo: { 24 }


NodeID 9 		PointsTo: { 18 }


NodeID 10 		PointsTo: { 20 }


NodeID 14 		PointsTo: { 15 }


NodeID 17 		PointsTo: { 18 }


NodeID 19 		PointsTo: { 20 }


NodeID 21 		PointsTo: { 22 }


NodeID 23 		PointsTo: { 24 }
```