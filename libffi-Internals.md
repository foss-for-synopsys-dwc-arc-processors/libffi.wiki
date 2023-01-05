# 1. libffi types

- Some examples of `libffi` types:

```c

// libffi\libffi\include\ffi.h.in
typedef struct _ffi_type
{
  size_t size;
  unsigned short alignment;
  unsigned short type;
  struct _ffi_type **elements;
} ffi_type;

// libffi\libffi\src\types.c
const ffi_type ffi_type_void = {
  1, 1, FFI_TYPE_VOID, NULL
};
// ARC:   {size = 1, alignment = 1, type = 0, elements = NULL}
// ARC64: {size = 1, alignment = 1, type = 0, elements = NULL}

// FFI_TYPEDEF(uint8, UINT8, FFI_TYPE_UINT8, const);
struct struct_align_uint8 {
  char c;
  UINT8 x;
};
const ffi_type ffi_type_uint8 = {
  sizeof(UINT8),
  offsetof(struct struct_align_uint8, x),
  FFI_TYPE_UINT8, NULL
};
// ARC:   {size = 1, alignment = 1, type = 5, elements = NULL}
// ARC64: {size = 1, alignment = 1, type = 5, elements = NULL}

// FFI_TYPEDEF(uint16, UINT16, FFI_TYPE_UINT16, const);
struct struct_align_uint16 {
  char c;
  UINT16 x;
};
const ffi_type ffi_type_uint16 = {
  sizeof(UINT16),
  offsetof(struct struct_align_uint16, x),
  FFI_TYPE_UINT16, NULL
};
// ARC:   {size = 2, alignment = 2, type = 7, elements = NULL}
// ARC64: {size = 2, alignment = 2, type = 7, elements = NULL}

// FFI_TYPEDEF(uint32, UINT32, FFI_TYPE_UINT32, const);
struct struct_align_uint32 {
  char c;
  UINT32 x;
};
const ffi_type ffi_type_uint32 = {
  sizeof(UINT32),
  offsetof(struct struct_align_uint32, x),
  FFI_TYPE_UINT32, NULL
};
// ARC:   {size = 4, alignment = 4, type = 9, elements = NULL}
// ARC64: {size = 4, alignment = 4, type = 9, elements = NULL}

// FFI_TYPEDEF(uint64, UINT64, FFI_TYPE_UINT64, const);
struct struct_align_uint64 {
  char c;
  UINT64 x;
};
const ffi_type ffi_type_uint64 = {
  sizeof(UINT64),
  offsetof(struct struct_align_uint64, x),
  FFI_TYPE_UINT64, NULL
};
// ARC:   {size = 8, alignment = 4, type = 11, elements = NULL}
// ARC64: {size = 8, alignment = 8, type = 11, elements = NULL}

// FFI_TYPEDEF(pointer, void*, FFI_TYPE_POINTER, const);
struct struct_align_pointer {
  char c;					\
  void* x;
};
const ffi_type ffi_type_pointer = {
  sizeof(void*),
  offsetof(struct struct_align_pointer, x),
  FFI_TYPE_POINTER, NULL
};
// ARC:   {size = 4, alignment = 4, type = 14, elements = NULL}
// ARC64: {size = 8, alignment = 8, type = 14, elements = NULL}

// FFI_TYPEDEF(float, float, FFI_TYPE_FLOAT, const);
struct struct_align_float {
  char c;
  float x;
};
const ffi_type ffi_type_float = {
  sizeof(float),
  offsetof(struct struct_align_float, x),
  FFI_TYPE_FLOAT, NULL
};
// ARC:   {size = 4, alignment = 4, type = 2, elements = NULL}
// ARC64: {size = 4, alignment = 4, type = 2, elements = NULL}

// FFI_TYPEDEF(double, double, FFI_TYPE_DOUBLE, const);
struct struct_align_double {
  char c;
  double x;
};
const ffi_type ffi_type_double = {
  sizeof(double),
  offsetof(struct struct_align_double, x),
  FFI_TYPE_DOUBLE, NULL
};
// ARC:   {size = 8, alignment = 4, type = 3, elements = NULL}
// ARC64: {size = 8, alignment = 8, type = 3, elements = NULL}
```

- Custom types (Ex: structures)

```c
typedef struct {
  char x1;
  char x2;
  char x3;
} Size3;


ffi_type* ffi_type_Size3_elements[] = 
        { &ffi_type_char, &ffi_type_char, &ffi_type_char, NULL };
ffi_type ffi_type_Size3;
ffi_type_Size3.type = FFI_TYPE_STRUCT;
ffi_type_Size3.size = sizeof(Size3);
ffi_type_Size3.alignment = alignof_slot(Size3);
ffi_type_Size3.elements = ffi_type_Size3_elements;
```

# 2. libffi ABI

```c
// libffi\libffi\src\arc\ffitarget.h
typedef enum ffi_abi
{
  FFI_FIRST_ABI = 0,
  FFI_ARCOMPACT,
  FFI_LAST_ABI,
  FFI_DEFAULT_ABI = FFI_ARCOMPACT
} ffi_abi;
```

# 3. libffi cif

```c
// libffi\libffi\include\ffi.h.in
typedef struct {
  ffi_abi abi;
  unsigned nargs;
  ffi_type **arg_types;
  ffi_type *rtype;
  unsigned bytes;
  unsigned flags;
#ifdef FFI_EXTRA_CIF_FIELDS
  FFI_EXTRA_CIF_FIELDS;
#endif
} ffi_cif;
```

# 4. libffi args

```c
// libffi\libffi\src\arm\ffitarget.h
typedef unsigned long          ffi_arg;
typedef signed long            ffi_sarg;
```

# 5. libffi closure

`libffi` also provides a way to write a generic function – a function that can accept and decode any combination of arguments.
This can be useful when writing an interpreter, or to provide wrappers for arbitrary functions.

## 5.1 Definition

```c
// libffi\libffi\include\ffi.h.in
typedef struct {
  union {
    char tramp[FFI_TRAMPOLINE_SIZE];
    void *ftramp;
  };
  ffi_cif   *cif;
  void     (*fun)(ffi_cif*,void*,void**,void*);
  void      *user_data;
} ffi_closure;
```

## 5.2 ffi_closure_alloc 

```c
void *ffi_closure_alloc (size_t size, void **code)
```

Allocate a chunk of memory holding `size` bytes.
This returns a pointer to the writable address, and sets `*code` to the corresponding executable address.
`size` should be sufficient to hold a `ffi_closure` object.

## 5.3 ffi_closure_free

```c
void ffi_closure_free (void *writable)
```

Free memory allocated using `ffi_closure_alloc`.
The argument is the writable address that was returned.

## 5.4 ffi_prep_closure_loc

```c
ffi_status ffi_prep_closure_loc (
        ffi_closure *closure, 
        ffi_cif *cif,
        void (*fun) (ffi_cif *cif, void *ret, void **args, void *user_data), 
        void *user_data, 
        void *codeloc)
```

Prepare a closure function. The arguments to ffi_prep_closure_loc are:

- **closure**: The address of a `ffi_closure` object; this is the writable address returned by `ffi_closure_alloc`.

- **cif**: The `ffi_cif` describing the function parameters. 
Note that this object, and the types to which it refers, must be kept alive until the closure itself is freed.

- **user_data**:  An arbitrary datum that is passed, uninterpreted, to your closure function.

- **codeloc**: The executable address returned by `ffi_closure_alloc`.

- **fun**: The function which will be called when the closure is invoked. 

`ffi_prep_closure_loc` will return `FFI_OK` if everything went ok, and one of the other `ffi_status` values on error.

After calling `ffi_prep_closure_loc`, you can cast codeloc to the appropriate pointer-to-function type.

```c
// libffi\libffi\src\arc\ffi.c
ffi_status
ffi_prep_closure_loc (ffi_closure * closure, ffi_cif * cif,
		      void (*fun) (ffi_cif *, void *, void **, void *),
		      void *user_data, void *codeloc)
{
  uint32_t *tramp = (uint32_t *) & (closure->tramp[0]);
  size_t address_ffi_closure = (size_t) ffi_closure_asm;

  switch (cif->abi)
    {
#if __SIZEOF_POINTER__ == 8
    case FFI_ARC64:
      FFI_ASSERT (tramp == codeloc);
      tramp[0] = CODE_ENDIAN (0x580a1fc0);	/* movl r8, pcl  */
      tramp[1] = CODE_ENDIAN (0x5c0b1f80);	/* movhl r12, limm */
      tramp[2] = CODE_ENDIAN ((uint32_t)(address_ffi_closure >> 32));
      tramp[3] = CODE_ENDIAN (0x5c051f8c);	/* orl r12, r12, limm */
      tramp[4] = CODE_ENDIAN ((uint32_t)(address_ffi_closure & 0xffffffff));
      tramp[5] = CODE_ENDIAN (0x20200300);	/* j [r12] */
      break;
#else
    case FFI_ARCOMPACT:
      FFI_ASSERT (tramp == codeloc);
      tramp[0] = CODE_ENDIAN (0x200a1fc0);	/* mov r8, pcl  */
      tramp[1] = CODE_ENDIAN (0x20200f80);	/* j [long imm] */
      tramp[2] = CODE_ENDIAN (ffi_closure_asm);
      break;
#endif

    default:
      return FFI_BAD_ABI;
    }

  closure->cif = cif;
  closure->fun = fun;
  closure->user_data = user_data;
  cacheflush (codeloc, FFI_TRAMPOLINE_SIZE, BCACHE);

  return FFI_OK;
}
```

## 5.5 Closure example


```c
// libffi\libffi\testsuite\libffi.closures\closure_simple.c
#include "ffitest.h"

static void
closure_test(ffi_cif* cif __UNUSED__, void* resp, void** args, void* userdata)
{
  *(ffi_arg*)resp =
    (int)*(int *)args[0] + (int)(*(int *)args[1])
    + (int)(*(int *)args[2])  + (int)(*(int *)args[3])
    + (int)(intptr_t)userdata;

  printf("%d %d %d %d: %d\n",
	 (int)*(int *)args[0], (int)(*(int *)args[1]),
	 (int)(*(int *)args[2]), (int)(*(int *)args[3]),
         (int)*(ffi_arg *)resp);

  CHECK((int)*(int *)args[0] == 0);
  CHECK((int)*(int *)args[1] == 1);
  CHECK((int)*(int *)args[2] == 2);
  CHECK((int)*(int *)args[3] == 3);
  CHECK((int)*(ffi_arg *)resp == 9);
}

typedef int (ABI_ATTR *closure_test_type0)(int, int, int, int);

int main (void)
{
  ffi_cif cif;
  void *code;
  ffi_closure *pcl = ffi_closure_alloc(sizeof(ffi_closure), &code);
  ffi_type * cl_arg_types[17];
  int res;

  cl_arg_types[0] = &ffi_type_uint;
  cl_arg_types[1] = &ffi_type_uint;
  cl_arg_types[2] = &ffi_type_uint;
  cl_arg_types[3] = &ffi_type_uint;
  cl_arg_types[4] = NULL;

  /* Initialize the cif */
  CHECK(ffi_prep_cif(&cif, ABI_NUM, 4,
		     &ffi_type_sint, cl_arg_types) == FFI_OK);

  CHECK(ffi_prep_closure_loc(pcl, &cif, closure_test,
                             (void *) 3 /* userdata */, code) == FFI_OK);

  res = (*(closure_test_type0)code)(0, 1, 2, 3);
  /* { dg-output "0 1 2 3: 9" } */

  printf("res: %d\n",res);
  /* { dg-output "\nres: 9" } */
  CHECK(res == 9);

  exit(0);
}
```
