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

 ARC/ARC64
===========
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

 ARC/ARC64
===========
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

 ARC/ARC64
===========
cif.bytes=4(ARC), 8(ARC64)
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

- DGTEST == 7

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

# 3. float_tests()

- DGTEST == 8

```c
float ABI_ATTR f_f (float a);
```

```
cif.nargs=1
cif.argtypes={ &ffi_type_float }
cif.rtype=&ffi_type_float
cif.args={ &f1 }
cif.bytes=4

regs:
  r0=f1
stack:
  empty
ret:
  r0 (1.1)
```

- DGTEST == 9

```c
float ABI_ATTR f_f2 (float a, float b);
```

```
cif.nargs=2
cif.argtypes={ &ffi_type_float, &ffi_type_float }
cif.rtype=&ffi_type_float
cif.args={ &f1, &f2 }
cif.bytes=8

regs:
  r0=f1, r1=f2
stack:
  empty
ret:
  r0 (0.3)
```

- DGTEST == 10

```c
float ABI_ATTR f_f4 (float a, float b, float c, float d);
```

```
cif.nargs=4
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float }
cif.rtype=&ffi_type_float
cif.args={ &f1, &f2, &f3, &f4 }
cif.bytes=16

regs:
  r0=f1, r1=f2, r2=f3, r3=f4
stack:
  empty
ret:
  r0 (1.0)
```

- DGTEST == 11

```c
float ABI_ATTR f_f8 (float a, float b, float c, float d,
                     float e, float f, float g, float h);
```

```
cif.nargs=8
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float }
cif.rtype=&ffi_type_float
cif.args={ &f1, &f2, &f3, &f4, &f5, &f6, &f7, &f8 }
cif.bytes=32

regs:
  r0=f1, r1=f2, r2=f3, r3=f4,
  r4=f5, r5=f6, r6=f7, r7=f8
stack:
  empty
ret:
  r0 (3.6)
```

- DGTEST == 12

```c
float ABI_ATTR f_f16 (float a, float b, float c, float d,
                      float e, float f, float g, float h,
                      float i, float j, float k, float l,
                      float m, float n, float o, float p);
```

```
cif.nargs=16
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float }
cif.rtype=&ffi_type_float
cif.args={ &f1,  &f2,  &f3,  &f4,  &f5,  &f6,  &f7,  &f8,
           &f9, &f10, &f11, &f12, &f13, &f14, &f15, &f16 }
cif.bytes=64

regs:
  r0=f1, r1=f2, r2=f3, r3=f4,
  r4=f5, r5=f6, r6=f7, r7=f8
stack:
  [sp+00]=f9,  [sp+16]=f13,
  [sp+04]=f10, [sp+20]=f14,
  [sp+08]=f11, [sp+24]=f15,
  [sp+12]=f12, [sp+28]=f16
ret:
  r0 (14.3)
```

- DGTEST == 13

```c
float ABI_ATTR f_f24 (float a, float b, float c, float d,
                      float e, float f, float g, float h,
                      float i, float j, float k, float l,
                      float m, float n, float o, float p,
                      float q, float s, float t, float u,
                      float v, float w, float x, float y);
```

```
cif.nargs=24
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float }
cif.rtype=&ffi_type_float
cif.args={  &f1,  &f2,  &f3,  &f4,  &f5,  &f6,  &f7,  &f8,
            &f9, &f10, &f11, &f12, &f13, &f14, &f15, &f16,
           &f17, &f18, &f19, &f20, &f21, &f22, &f23, &f24 }
cif.bytes=96

regs:
  r0=f1, r1=f2, r2=f3, r3=f4,
  r4=f5, r5=f6, r6=f7, r7=f8
stack:
  [sp+00]=f9,  [sp+16]=f13, [sp+32]=f17, [sp+48]=f21,
  [sp+04]=f10, [sp+20]=f14, [sp+36]=f18, [sp+52]=f22,
  [sp+08]=f11, [sp+24]=f15, [sp+40]=f19, [sp+56]=f23,
  [sp+12]=f12, [sp+28]=f16, [sp+44]=f20, [sp+60]=f24
ret:
  r0 (32.1)
```

# 4. double_tests()

- DGTEST == 14

```c
double ABI_ATTR d_d (double a);
```

```
cif.nargs=1
cif.argtypes={ &ffi_type_double }
cif.rtype=&ffi_type_double
cif.args={ &d1 }
cif.bytes=8

regs:
  r0=d1.lo, r1=d1.hi
stack:
  empty
ret:
  r1:r0 (1.1)
```

- DGTEST == 15

```c
double ABI_ATTR d_d2 (double a, double b);
```

```
cif.nargs=2
cif.argtypes={ &ffi_type_double, &ffi_type_double }
cif.rtype=&ffi_type_double
cif.args={ &d1, &d2 }
cif.bytes=16

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi
stack:
  empty
ret:
  r1:r0 (0.3)
```

- DGTEST == 16

```c
double ABI_ATTR d_d4 (double a, double b, double c, double d);
```

```
cif.nargs=4
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double }
cif.rtype=&ffi_type_double
cif.args={ &d1, &d2, &d3, &d4 }
cif.bytes=32

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=d3.lo, r5=d3.hi, r6=d4.lo, r7=d4.hi
stack:
  empty
ret:
  r1:r0 (1.0)
```

- DGTEST == 17

```c
double ABI_ATTR d_d8 (double a, double b, double c, double d,
                      double e, double f, double g, double h);
```

```
cif.nargs=8
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double }
cif.rtype=&ffi_type_double
cif.args={ &d1, &d2, &d3, &d4, &d5, &d6, &d7, &d8 }
cif.bytes=64

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=d3.lo, r5=d3.hi, r6=d4.lo, r7=d4.hi
stack:
  [sp+00]=d5.lo, [sp+16]=d7.lo,
  [sp+04]=d5.hi, [sp+20]=d7.hi,
  [sp+08]=d6.lo, [sp+24]=d8.lo,
  [sp+12]=d6.hi, [sp+28]=d8.hi
ret:
  r1:r0 (3.6)
```

- DGTEST == 18

```c
double ABI_ATTR d_d16 (double a, double b, double c, double d,
                       double e, double f, double g, double h,
                       double i, double j, double k, double l,
                       double m, double n, double o, double p);
```

```
cif.nargs=16
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double }
cif.rtype=&ffi_type_double
cif.args={ &d1,  &d2,  &d3,  &d4,  &d5,  &d6,  &d7,  &d8,
           &d9, &d10, &d11, &d12, &d13, &d14, &d15, &d16 }
cif.bytes=128

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=d3.lo, r5=d3.hi, r6=d4.lo, r7=d4.hi
stack:
  [sp+00]=d5.lo, [sp+24]= d8.lo, [sp+48]=d11.lo, [sp+72]=d14.lo,
  [sp+04]=d5.hi, [sp+28]= d8.hi, [sp+52]=d11.hi, [sp+76]=d14.hi,
  [sp+08]=d6.lo, [sp+32]= d9.lo, [sp+56]=d12.lo, [sp+80]=d15.lo,
  [sp+12]=d6.hi, [sp+36]= d9.hi, [sp+60]=d12.hi, [sp+84]=d15.hi,
  [sp+16]=d7.lo, [sp+40]=d10.lo, [sp+64]=d13.lo, [sp+88]=d16.lo,
  [sp+20]=d7.hi, [sp+44]=d10.hi, [sp+68]=d13.hi, [sp+92]=d16.hi
ret:
  r1:r0 (14.3)
```

# 5. pointer_tests()

- DGTEST == 19

```c
void* ABI_ATTR vp_vpdpcpsp (void* a, double* b, char* c, Int* d);
```

```
cif.nargs=1
cif.argtypes={ &ffi_type_pointer, &ffi_type_pointer, &ffi_type_pointer, &ffi_type_pointer }
cif.rtype=&ffi_type_pointer
cif.args={ &puc1, &pd2, &pstr3, &pI4 }
cif.bytes=16

regs:
  r0=puc1, r1=pd2, r2=pstr3, r3=pI4
stack:
  empty
ret:
  r0 (ptr)
```


# 6. mixed_number_tests()

- DGTEST == 20

```c
uchar ABI_ATTR uc_ucsil (uchar a, ushort b, uint c, ulong d);
```

```
cif.nargs=4
cif.argtypes={ &ffi_type_uchar, &ffi_type_ushort, &ffi_type_uint, &ffi_type_ulong }
cif.rtype=&ffi_type_uchar
cif.args={ &uc1, &us2, &ui3, &ul4 }
cif.bytes=16

regs:
  r0=uc1, r1=us2, r2=ui3, r3=ul4
stack:
  empty
ret:
  r0 (255)
```

- DGTEST == 21

```c
double ABI_ATTR d_iidd (int a, int b, double c, double d);
```

```
cif.nargs=4
cif.argtypes={ &ffi_type_sint, &ffi_type_sint, &ffi_type_double, &ffi_type_double }
cif.rtype=&ffi_type_double
cif.args={ &i1, &i2, &d3, &d4 }
cif.bytes=24

regs:
  r0=i1, r1=i2, r2=d3.lo, r3=d3.hi,
  r4=d4.lo, r5=d4.hi
stack:
  empty
ret:
  r1:r0 (3.7)
```

- DGTEST == 22

```c
double ABI_ATTR d_iiidi (int a, int b, int c, double d, 
                         int e);
```

```
cif.nargs=5
cif.argtypes={ &ffi_type_sint, &ffi_type_sint, &ffi_type_sint, &ffi_type_double,
               &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &i1, &i2, &i3, &d4, &i5 }
cif.bytes=24

regs:
  r0=i1, r1=i2, r2=i3, r3=d4.lo,
  r4=d4.hi, r5=i5
stack:
  empty
ret:
  r1:r0 (11.4)
```

- DGTEST == 23

```c
double ABI_ATTR d_idid (int a, double b, int c, double d);
```

```
cif.nargs=4
cif.argtypes={ &ffi_type_sint, &ffi_type_double, &ffi_type_sint, &ffi_type_double }
cif.rtype=&ffi_type_double
cif.args={ &i1, &d2, &i3, &d4 }
cif.bytes=24

regs:
  r0=i1, r1=d2.lo, r2=d2.hi, r3=i3,
  r4=d4.lo, r5=d4.hi
stack:
  empty
ret:
  r1:r0 (4.6)
```

- DGTEST == 24

```c
double ABI_ATTR d_fdi (float a, double b, int c);
```

```
cif.nargs=3
cif.argtypes={ &ffi_type_float, &ffi_type_double, &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &f1, &d2, &i3 }
cif.bytes=16

regs:
  r0=f1, r1=d2.lo, r2=d2.hi, r3=i3
stack:
  empty
ret:
  r1:r0 (3.3)
```

- DGTEST == 25

```c
ushort ABI_ATTR us_cdcd (char a, double b, char c, double d);
```

```
cif.nargs=4
cif.argtypes={ &ffi_type_char, &ffi_type_double, &ffi_type_char, &ffi_type_double }
cif.rtype=&ffi_type_ushort
cif.args={ &c1, &d2, &c3, &d4 }
cif.bytes=24

regs:
  r0=c1, r1=d2.lo, r2=d2.hi, r3=c3,
  r4=d4.lo, r5=d4.hi
stack:
  empty
ret:
  r0 (98)
```

- DGTEST == 26

```c
long long ABI_ATTR ll_iiilli (int a, int b, int c, long long d,
                              int e);
```

```
cif.nargs=5
cif.argtypes={ &ffi_type_sint, &ffi_type_sint, &ffi_type_sint, &ffi_type_slonglong,
               &ffi_type_sint }
cif.rtype=&ffi_type_slonglong
cif.args={ &i1, &i2, &i3, &ll1, &i13 }
cif.bytes=24

regs:
  r0=i1, r1=i2, r2=i3, r3=ll1.lo,
  r4=ll1.hi, r5=i13
stack:
  empty
ret:
  r1:r0 (r)
```

- DGTEST == 27

```c
long long ABI_ATTR ll_flli (float a, long long b, int c);
```

```
cif.nargs=3
cif.argtypes={ &ffi_type_float, &ffi_type_slonglong, &ffi_type_sint }
cif.rtype=&ffi_type_slonglong
cif.args={ &f13, &ll1, &i13 }
cif.bytes=16

regs:
  r0=f13, r1=ll1.lo, r2=ll1.hi, r3=i13
stack:
  empty
ret:
  r1:r0 (r)
```

- DGTEST == 28

```c
float ABI_ATTR f_fi (float a, int z);
```

```
cif.nargs=2
cif.argtypes={ &ffi_type_float, &ffi_type_sint }
cif.rtype=&ffi_type_float
cif.args={ &f1, &i9 }
cif.bytes=8

regs:
  r0=f1, r1=i9
stack:
  empty
ret:
  r0 (9.1)
```

- DGTEST == 29

```c
float ABI_ATTR f_f2i (float a, float b, int z);
```

```
cif.nargs=3
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_sint }
cif.rtype=&ffi_type_float
cif.args={ &f1, &f2, &i9 }
cif.bytes=12

regs:
  r0=f1, r1=f2, r2=i9
stack:
  empty
ret:
  r0 (9.3)
```

- DGTEST == 30

```c
float ABI_ATTR f_f3i (float a, float b, float c, int z);
```

```
cif.nargs=4
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_sint }
cif.rtype=&ffi_type_float
cif.args={ &f1, &f2, &f3, &i9 }
cif.bytes=16

regs:
  r0=f1, r1=f2, r2=f3, r3=i9
stack:
  empty
ret:
  r0 (9.6)
```

- DGTEST == 31

```c
float ABI_ATTR f_f4i (float a, float b, float c, float d,
                      int z);
```

```
cif.nargs=5
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_sint }
cif.rtype=&ffi_type_float
cif.args={ &f1, &f2, &f3, &f4, &i9 }
cif.bytes=20

regs:
  r0=f1, r1=f2, r2=f3, r3=f4,
  r4=i9
stack:
  empty
ret:
  r0 (10)
```

- DGTEST == 32

```c
float ABI_ATTR f_f7i (float a, float b, float c, float d,
                      float e, float f, float g, int z);
```

```
cif.nargs=8
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_sint }
cif.rtype=&ffi_type_float
cif.args={ &f1, &f2, &f3, &f4, &f5, &f6, &f7, &i9 }
cif.bytes=32

regs:
  r0=f1, r1=f2, r2=f3, r3=f4,
  r4=f5, r5=f6, r6=f7, r7=i9
stack:
  empty
ret:
  r0 (11.8)
```

- DGTEST == 33

```c
float ABI_ATTR f_f8i (float a, float b, float c, float d,
                      float e, float f, float g, float h,
                      int z);
```

```
cif.nargs=9
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float, 
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_sint }
cif.rtype=&ffi_type_float
cif.args={ &f1, &f2, &f3, &f4, &f5, &f6, &f7, &f8,
           &i9 }
cif.bytes=36

regs:
  r0=f1, r1=f2, r2=f3, r3=f4,
  r4=f5, r5=f6, r6=f7, r7=f8
stack:
  [sp+00]=i9
ret:
  r0 (12.6)
```

- DGTEST == 34

```c
float ABI_ATTR f_f12i (float a, float b, float c, float d,
                       float e, float f, float g, float h,
                       float i, float j, float k, float l,
                       int z);
```

```
cif.nargs=13
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float, 
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_sint }
cif.rtype=&ffi_type_float
cif.args={ &f1,  &f2,  &f3,  &f4, &f5, &f6, &f7, &f8,
           &f9, &f10, &f11, &f12, &i9 }
cif.bytes=52

regs:
  r0=f1, r1=f2, r2=f3, r3=f4,
  r4=f5, r5=f6, r6=f7, r7=f8
stack:
  [sp+00]=f9,  [sp+16]=i9
  [sp+04]=f10,
  [sp+08]=f11,
  [sp+12]=f12,
ret:
  r0 (17.1)
```

- DGTEST == 35

```c
float ABI_ATTR f_f13i (float a, float b, float c, float d,
                       float e, float f, float g, float h,
                       float i, float j, float k, float l,
                       float m, int z);
```

```
cif.nargs=14
cif.argtypes={ &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float,
               &ffi_type_float, &ffi_type_sint }
cif.rtype=&ffi_type_float
cif.args={ &f1,  &f2,  &f3,  &f4,  &f5, &f6, &f7, &f8,
           &f9, &f10, &f11, &f12, &f13, &i9 }
cif.bytes=56

regs:
  r0=f1, r1=f2, r2=f3, r3=f4,
  r4=f5, r5=f6, r6=f7, r7=f8
stack:
  [sp+00]=f9,  [sp+16]=f13,
  [sp+04]=f10, [sp+20]=i9
  [sp+08]=f11,
  [sp+12]=f12,
ret:
  r0 ()
```

- DGTEST == 36

```c
double ABI_ATTR d_di (double a, int z);
```

```
cif.nargs=2
cif.argtypes={ &ffi_type_double, &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &d1, &i9 }
cif.bytes=12

regs:
  r0=d1.lo, r1=d1.hi, r2=i9
stack:
  empty
ret:
  r1:r0 (9.1)
```

- DGTEST == 37

```c
double ABI_ATTR d_d2i (double a, double b, int z);
```

```
cif.nargs=3
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &d1, &d2, &i9 }
cif.bytes=20

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=i9
stack:
  empty
ret:
  r1:r0 (9.3)
```

- DGTEST == 38

```c
double ABI_ATTR d_d3i (double a, double b, double c, int z);
```

```
cif.nargs=4
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &d1, &d2, &d3, &i9 }
cif.bytes=28

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=d3.lo, r5=d3.hi, r6=i9
stack:
  empty
ret:
  r1:r0 (9.6)
```

- DGTEST == 39

```c
double ABI_ATTR d_d4i (double a, double b, double c, double d,
                       int z);
```

```
cif.nargs=5
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &d1, &d2, &d3, &d4, &i9 }
cif.bytes=36

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=d3.lo, r5=d3.hi, r6=d4.lo, r7=d4.hi
stack:
  [sp+00]=i9
ret:
  r1:r0 (10)
```

- DGTEST == 40

```c
double ABI_ATTR d_d7i (double a, double b, double c, double d,
                       double e, double f, double g, int z);
```

```
cif.nargs=8
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double, 
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &d1, &d2, &d3, &d4, &d5, &d6, &d7, &i9 }
cif.bytes=?

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=d3.lo, r5=d3.hi, r6=d4.lo, r7=d4.hi
stack:
  [sp+00]=d5.lo, [sp+16]=d7.lo,
  [sp+04]=d5.hi, [sp+20]=d7.hi,
  [sp+08]=d6.lo, [sp+24]=i9
  [sp+12]=d6.hi,
ret:
  r1:r0 (11.8)
```

- DGTEST == 41

```c
double ABI_ATTR d_d8i (double a, double b, double c, double d,
                       double e, double f, double g, double h,
                       int z);
```

```
cif.nargs=9
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &d1, &d2, &d3, &d4, &d5, &d6, &d7, &d8,
           &i9 }
cif.bytes=?

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=d3.lo, r5=d3.hi, r6=d4.lo, r7=d4.hi
stack:
  [sp+00]=d5.lo, [sp+16]=d7.lo, [sp+32]=i9
  [sp+04]=d5.hi, [sp+20]=d7.hi,
  [sp+08]=d6.lo, [sp+24]=d8.lo,
  [sp+12]=d6.hi, [sp+28]=d8.hi,
ret:
  r1:r0 (12.6)
```

- DGTEST == 42

```c
double ABI_ATTR d_d12i (double a, double b, double c, double d,
                        double e, double f, double g, double h,
                        double i, double j, double k, double l,
                        int z);
```

```
cif.nargs=13
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &d1,  &d2,  &d3,  &d4, &d5, &d6, &d7, &d8,
           &d9, &d10, &d11, &d12, &i9 }
cif.bytes=?

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=d3.lo, r5=d3.hi, r6=d4.lo, r7=d4.hi
stack:
  [sp+00]=d5.lo, [sp+16]=d7.lo, [sp+32]=d9.lo,  [sp+48]=d11.lo, [sp+64]=i9
  [sp+04]=d5.hi, [sp+20]=d7.hi, [sp+36]=d9.hi,  [sp+52]=d11.hi,
  [sp+08]=d6.lo, [sp+24]=d8.lo, [sp+40]=d10.lo, [sp+56]=d12.lo,
  [sp+12]=d6.hi, [sp+28]=d8.hi, [sp+44]=d10.hi, [sp+60]=d12.hi,
ret:
  r1:r0 (17.1)
```

- DGTEST == 43

```c
double ABI_ATTR d_d13i (double a, double b, double c, double d,
                        double e, double f, double g, double h,
                        double i, double j, double k, double l,
                        double m, int z);
```

```
cif.nargs=14
cif.argtypes={ &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_double, &ffi_type_double, &ffi_type_double,
               &ffi_type_double, &ffi_type_sint }
cif.rtype=&ffi_type_double
cif.args={ &d1,  &d2,  &d3,  &d4,  &d5, &d6, &d7, &d8, 
           &d9, &d10, &d11, &d12, &d13, &i9 }
cif.bytes=?

regs:
  r0=d1.lo, r1=d1.hi, r2=d2.lo, r3=d2.hi,
  r4=d3.lo, r5=d3.hi, r6=d4.lo, r7=d4.hi
stack:
  [sp+00]=d5.lo, [sp+16]=d7.lo, [sp+32]=d9.lo,  [sp+48]=d11.lo, [sp+64]=d13.lo,
  [sp+04]=d5.hi, [sp+20]=d7.hi, [sp+36]=d9.hi,  [sp+52]=d11.hi, [sp+68]=d13.hi,
  [sp+08]=d6.lo, [sp+24]=d8.lo, [sp+40]=d10.lo, [sp+56]=d12.lo, [sp+72]=i9
  [sp+12]=d6.hi, [sp+28]=d8.hi, [sp+44]=d10.hi, [sp+60]=d12.hi,
ret:
  r1:r0 (18.5)
```
