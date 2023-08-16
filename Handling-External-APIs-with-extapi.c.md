Prior to SVF version 2.7, the handling of External API was using [ExtAPI.json](https://github.com/SVF-tools/SVF/wiki/Specifications-in-ExtAPI.json).

## Background
In C/C++, external APIs refer to a set of functions provided by a library or framework. These functions enable your program to interact with and utilize the functionality offered by that external entity. However, when C/C++ programs are compiled into LLVM IR, these external APIs are often only declared rather than defined. This poses challenges for static analyzers.

To address the undefined external APIs, SVF introduces an "extapi.c" file that contains implementations of these external API functions. When SVF encounters external APIs during its analysis, it extracts the corresponding function bodies from the "extapi.c" file . Simultaneously, SVF allows users the flexibility to define their own function bodies for external APIs, tailored to specific requirements or scenarios. 

The functions in "extapi.c" are divided into two categories: 
1. the functionality is implemented by the function body, 
2. the functionality is implemented by SVF.

## The functionality is implemented by the function body

The function implementations in extapi.c are intended for use when constructing the Program Assignment Graph (PAG) in SVF. For example,
```
char *asctime_r(const void *tm, char *buf)
{
    return buf;
}
```
After the execution of `asctime_r()`, the pointer to the parameter `buf` is returned to the user's end through the `return value`. The above approach captures the side-effects of `asctime_r()`. This eliminates the need to write the complete `asctime_r()` code.

## The functionality is implemented by SVF.

Intuitively, the functionality of external APIs should all be implemented within their function bodies. However, for certain specific external functions, specialized logical processing by SVF is necessary. Take the `malloc()` function for instance. It allocates an object to its return value, and achieving this functionality through conventional code methods might not be feasible. As a result, we introduce an annotation to the `malloc()` function: 
```
__attribute__((annotate("ALLOC_RET")))
void *malloc(unsigned long size)
{
    return NULL;
} 
```
When SVF encounters the malloc() function, it allocates an object to the return value of `malloc()` based on the `ALLOC_RET` annotation.

### Annotation Explanation

Functions with `__attribute__((annotate("XXX")))` will be handle by SVF specifcially.
Their logical behaviours can't be described by C/C++ language. For example, "`malloc()`" functionality is to alloc an object to it's return value.

    The description of methodProperties is as follows:

        SVF,          // inform SVF that this function is managed by SVF and should not use its body.
        ALLOC_RET,    // returns a ptr to a newly allocated object
        ALLOC_ARGi    // stores a pointer to an allocated object in *argi
        REALLOC_RET,  // returns a ptr to another allocated object
        STATIC,       // retval points to an unknown static var X
        MEMSET,       // memcpy() operations
        MEMCPY,       // memset() operations
        OVERWRITE,    // svf function overwrite app function

### Function declaration and Function definition mapping relationship in SVF

Due to the introduction of "extapi.c", SVF analysis will involve two modules (assuming the user has only one file to analyze): the "extapi" module and the "app" module. The corresponding "declaration" and "definition" are abbreviated as:
```
extapi moudle: ExtDecl, ExtDef;
app module:    APPDecl, APPDef;
```
The mapping table of function declarations and definitions in the "extapi" module and the "app" module is as follows:
                                       
    | ------- | ----------------- | --------------- | ----------------- | ----------- |
    |         |      AppDef       |     AppDecl     |      ExtDef       |   ExtDecl   |
    | ------- | ----------------- | --------------- | ----------------- | ----------- |
    | AppDef  |        X          | FunDefToDeclsMap| FunDeclToDefMap   |      X      |
    | ------- | ----------------- | --------------- | ----------------- | ----------- |
    | AppDecl | FunDeclToDefMap   |        X        | FunDeclToDefMap   |      X      |
    | ------- | ----------------- | --------------- | ----------------- | ----------- |
    | ExtDef  | FunDefToDeclsMap  | FunDefToDeclsMap|        X          |      X      |
    | ------- | ----------------- | --------------- | ----------------- | ----------- |
    | ExtDecl | FunDeclToDefMap   |        X        |        X          | ExtFuncsVec |
    | ------- | ----------------- | --------------- | ----------------- | ----------- |

Most of the decl->def and def->decl relationships in this table are clear. Below, we give explanations for three relationships that can be easily confused.

#### AppDef -> ExtDef (overwrite)
When a user wants to use functions in extapi.c to overwrite the functions defined in the app code, two relationships, "AppDef -> ExtDef" and "ExtDef -> AppDef" are used.
Use Ext function definition to override the App function definition (Ext function with "__attribute__((annotate("OVERWRITE")))" in extapi.c).
The app function definition will be changed to an app function declaration.
Then, put the app function declaration and its corresponding Ext function definition into FunDeclToDefMap/FunDefToDeclsMap.

For example,
App function: 
```
char* foo(char *a, char *b)
{
   return a;
}
```
Ext function: 
```
__attribute__((annotate("OVERWRITE")))
char* foo(char *a, char *b)
{
   return b;
}
```
            
When SVF handles the `foo()` function in the App module, 
the definition of 
```
char* foo(char *a, char *b)
{
   return a;
}
```
will be changed to a declaration
```
foo: char* foo(char *a, char *b);
```
Then, 
```
foo: char* foo(char *a, char *b); 
```
and
```
__attribute__((annotate("OVERWRITE")))
char* foo(char *a, char *b){return b;}
```
will be put into FunDeclToDefMap
#### ExtDef -> AppDef (overwrite): 
```
char* foo(char *a, char *b)
{
   return b;
} 
```
and
```
char* foo(char *a, char *b);
```
are put into FunDefToDeclsMap;

#### ExtDecl -> ExtDecl:
In principle, all functions in extapi.c have bodies (definitions), but some functions (those starting with "`sse_`") 
have only function declarations without definitions. ExtFuncsVec is used to record function declarations starting with "`sse_`" that are used.
    
For example, 
App function: 
```
void foo()
{
   call memcpy();
}
```
Ext function: 
```
declare sse_check_overflow();

void* memcpy()
{
   sse_check_overflow();
}
```
`sse_check_overflow()` used in the Ext function but not in the App function.
`sse_check_overflow` should be kept in ExtFuncsVec.

