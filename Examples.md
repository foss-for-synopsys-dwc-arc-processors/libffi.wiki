
# 1. void_tests()

- DGTEST == 1

```c
void ABI_ATTR v_v (void);
```

```
cif.nargs=0
cif.argtypes={}
cif.rtype=&ffi_type_void
cif.args={}
cif.bytes=0

regs:
  empty
stack:
  empty
ret:
  void
```

# 2. int_tests()

- DGTEST == 2

```c
int ABI_ATTR i_v (void);
```

```
cif.nargs=0
cif.argtypes={}
cif.rtype=&ffi_type_sint
cif.args={}
cif.bytes=0

regs:
  empty
stack:
  empty
ret:
  r0 (99)
```

- DGTEST == 3

```c
int ABI_ATTR i_i (int a);
```

```
cif.nargs=1
cif.argtypes={ &ffi_type_sint }
cif.rtype=&ffi_type_sint
cif.args={ &i1 }
cif.bytes=4

regs:
  r0=i1
stack:
  empty
ret:
  r0 (2)
```

- DGTEST == 4

```c
int ABI_ATTR i_i2 (int a, int b);
```

```
cif.nargs=2
cif.argtypes={ &ffi_type_sint, &ffi_type_sint }
cif.rtype=&ffi_type_sint
cif.args={ &i1, &i2 }
cif.bytes=8

regs:
  r0=i1, r1=i2
stack:
  empty
ret:
  r0 (3)
```

- DGTEST == 5

```c
int ABI_ATTR i_i4 (int a, int b, int c, int d);
```

```
cif.nargs=4
cif.argtypes={ &ffi_type_sint, &ffi_type_sint, &ffi_type_sint, &ffi_type_sint }
cif.rtype=&ffi_type_sint
cif.args={ &i1, &i2, &i3, &i4 }
cif.bytes=16

regs:
  r0=i1, r1=i2, r2=i3, r3=i4
stack:
  empty
ret:
  r0 (10)
```

- DGTEST == 6

```c
int ABI_ATTR i_i8 (int a, int b, int c, int d, 
                   int e, int f, int g, int h);
```

```
cif.nargs=8
cif.argtypes={ &ffi_type_sint, &ffi_type_sint, &ffi_type_sint, &ffi_type_sint,
               &ffi_type_sint, &ffi_type_sint, &ffi_type_sint, &ffi_type_sint }
cif.rtype=&ffi_type_sint
cif.args={ &i1, &i2, &i3, &i4, &i5, &i6, &i7, &i8 }
cif.bytes=32

regs:
  r0=i1, r1=i2, r2=i3, r3=i4
  r4=i5, r5=i6, r6=i7, r7=i8
stack:
  empty
ret:
  r0 (36)
```

- DGTEST == 6

```c
int ABI_ATTR i_i16 (int a, int b, int c, int d,
                    int e, int f, int g, int h,
                    int i, int j, int k, int l,
                    int m, int n, int o, int p);
```

```
cif.nargs=16
cif.argtypes={ &ffi_type_sint, &ffi_type_sint, &ffi_type_sint, &ffi_type_sint,
               &ffi_type_sint, &ffi_type_sint, &ffi_type_sint, &ffi_type_sint,
               &ffi_type_sint, &ffi_type_sint, &ffi_type_sint, &ffi_type_sint,
               &ffi_type_sint, &ffi_type_sint, &ffi_type_sint, &ffi_type_sint }
cif.rtype=&ffi_type_sint
cif.args={ &i1,  &i2,  &i3,  &i4,  &i5,  &i6,  &i7,  &i8,
           &i9, &i10, &i11, &i12, &i13, &i14, &i15, &i16 }
cif.bytes=64

regs:
  r0=i1, r1=i2, r2=i3, r3=i4
  r4=i5, r5=i6, r6=i7, r7=i8
stack:
  [sp+00]=i9,  [sp+16]=i13,
  [sp+04]=i10, [sp+20]=i14,
  [sp+08]=i11, [sp+24]=i15,
  [sp+12]=i12, [sp+28]=i16
ret:
  r0 (143)
```
