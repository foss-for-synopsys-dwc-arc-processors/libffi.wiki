# 1. defines

```c
// libffi\libffi\testsuite\libffi.bhaible\test-callback.c
#define ABI_NUM FFI_DEFAULT_ABI
```

# 2. void_tests()

- DGTEST == 1

```c
void v_v_simulator (ffi_cif* cif, void* retp, /*const*/ void* /*const*/ *args, void* data)
{
  if (data != (void*)&v_v) { 
    fprintf(out,"wrong data for v_v\n");
    exit(1);
  }
  fprintf(out,"void f(void):\n");
  fflush(out);
}

void ABI_ATTR v_v (void)
{
  fprintf(out,"void f(void):\n");
  fflush(out);
}

int main (void)
{
  void* callback_code;
  void* callback_writable;

  ...

#if (!defined(DGTEST)) || DGTEST == 1  
  v_v();
  clear_traces();
  callback_writable = ffi_closure_alloc(sizeof(ffi_closure),&callback_code);
  if (!callback_writable)
    abort();
  {
    ffi_cif cif;
    if (ffi_prep_cif(&cif, ABI_NUM, 0, &ffi_type_void, NULL) != FFI_OK)
      abort();

    if (ffi_prep_closure_loc(callback_writable,  // ffi_closure *closure       
                             &cif,               // ffi_cif *cif
                             v_v_simulator,      // void (*fun) (...)
                             (void*)&v_v,        // void *user_data
                             callback_code       // void *codeloc
                            ) != FFI_OK)
    {
      abort();
    }
    ((void (ABI_ATTR *) (void)) callback_code) ();
  }
  ffi_closure_free(callback_writable);
#endif

  ...

  return 0;
}
```

# 3. int_tests()

- DGTEST == 4

```c
void i_i2_simulator (ffi_cif* cif, void* retp, /*const*/ void* /*const*/ *args, void* data)
{
  if (data != (void*)&i_i2) { 
    fprintf(out,"wrong data for i_i2\n"); 
    exit(1); 
  }
 
  {
    int a = *(int*)(*args++);
    int b = *(int*)(*args++);
    int r=a+b;
    fprintf(out,"int f(2*int):(%d,%d)",a,b);
    fflush(out);
    *(ffi_arg*)retp = r;
  }
}

int ABI_ATTR i_i2 (int a, int b)
{
  int r=a+b;
  fprintf(out,"int f(2*int):(%d,%d)",a,b);
  fflush(out);
  return r;
}

int i1=1, i2=2;

int main (void)
{
  void* callback_code;
  void* callback_writable;

  ...

  int ir;

#if (!defined(DGTEST)) || DGTEST == 4    
    ir = i_i2(i1,i2);
    fprintf(out,"->%d\n",ir);
    fflush(out);
    ir = 0; clear_traces();
    ALLOC_CALLBACK();
    {
      ffi_type* argtypes[] = { &ffi_type_sint, &ffi_type_sint };
      ffi_cif cif;
      FFI_PREP_CIF(cif,argtypes,ffi_type_sint);
      PREP_CALLBACK(cif,i_i2_simulator,(void*)&i_i2);
      ir = ((int (ABI_ATTR *) (int,int)) callback_code) (i1,i2);
    }
    FREE_CALLBACK();
    fprintf(out,"->%d\n",ir);
    fflush(out);
#endif

  ...

  return 0;
}
```

# 4. float_tests()

- DGTEST == 10

```c
void f_f4_simulator (ffi_cif* cif, void* retp, /*const*/ void* /*const*/ *args, void* data)
{
  if (data != (void*)&f_f4) {
    fprintf(out,"wrong data for f_f4\n"); 
    exit(1); 
  }
 
  {
    float a = *(float*)(*args++);
    float b = *(float*)(*args++);
    float c = *(float*)(*args++);
    float d = *(float*)(*args++);
    float r=a+b+c+d;
    fprintf(out,"float f(4*float):(%g,%g,%g,%g)",a,b,c,d);
    fflush(out);
    *(float*)retp = r;
  }
}

float ABI_ATTR f_f4 (float a, float b, float c, float d)
{
  float r=a+b+c+d;
  fprintf(out,"float f(4*float):(%g,%g,%g,%g)",a,b,c,d);
  fflush(out);
  return r;
}

float f1=0.1f, f2=0.2f, f3=0.3f, f4=0.4f;

int main (void)
{
  void* callback_code;
  void* callback_writable;

  ...

  float fr;

#if (!defined(DGTEST)) || DGTEST == 10
    fr = f_f4(f1,f2,f3,f4);
    fprintf(out,"->%g\n",fr);
    fflush(out);
    fr = 0.0; clear_traces();
    ALLOC_CALLBACK();
    {
      ffi_type* argtypes[] = { &ffi_type_float, &ffi_type_float, &ffi_type_float, &ffi_type_float };
      ffi_cif cif;
      FFI_PREP_CIF(cif,argtypes,ffi_type_float);
      PREP_CALLBACK(cif,f_f4_simulator,(void*)&f_f4);
      fr = ((float (ABI_ATTR *) (float,float,float,float)) callback_code) (f1,f2,f3,f4);
    }
    FREE_CALLBACK();
    fprintf(out,"->%g\n",fr);
    fflush(out);
#endif

  ...

  return 0;
}

```

# 5. double_tests()

- DGTEST == 14

```c
void d_d_simulator (ffi_cif* cif, void* retp, /*const*/ void* /*const*/ *args, void* data)
{
  if (data != (void*)&d_d) { 
    fprintf(out,"wrong data for d_d\n"); 
    exit(1); 
  }
 
  {
    double a = *(double*)(*args++);
    double r=a+1.0;
    fprintf(out,"double f(double):(%g)",a);
    fflush(out);
    *(double*)retp = r;
  }
}

double ABI_ATTR d_d (double a)
{
  double r=a+1.0;
  fprintf(out,"double f(double):(%g)",a);
  fflush(out);
  return r;
}

double d1=0.1;

int main (void)
{
  void* callback_code;
  void* callback_writable;

  ...

  double dr;

#if (!defined(DGTEST)) || DGTEST == 14
    dr = d_d(d1);
    fprintf(out,"->%g\n",dr);
    fflush(out);
    dr = 0.0; clear_traces();
    ALLOC_CALLBACK();
    {
      ffi_type* argtypes[] = { &ffi_type_double };
      ffi_cif cif;
      FFI_PREP_CIF(cif,argtypes,ffi_type_double);
      PREP_CALLBACK(cif,d_d_simulator,(void*)&d_d);
      dr = ((double (ABI_ATTR *) (double)) callback_code) (d1);
    }
    FREE_CALLBACK();
    fprintf(out,"->%g\n",dr);
    fflush(out);
#endif

  ...

  return 0;
}
```

# 6. pointer_tests()

- DGTEST == 19

```c
void vp_vpdpcpsp_simulator (ffi_cif* cif, void* retp, /*const*/ void* /*const*/ *args, void* data)
{
  if (data != (void*)&vp_vpdpcpsp) {
    fprintf(out,"wrong data for vp_vpdpcpsp\n");
    exit(1);
  }
  
  {
    void* a = *(void* *)(*args++);
    double* b = *(double* *)(*args++);
    char* c = *(char* *)(*args++);
    Int* d = *(Int* *)(*args++);
    void* ret = (char*)b + 1;
    fprintf(out,"void* f(void*,double*,char*,Int*):(0x%p,0x%p,0x%p,0x%p)",a,b,c,d);
    fflush(out);
    *(void* *)retp = ret;
  }
}

void* ABI_ATTR vp_vpdpcpsp (void* a, double* b, char* c, Int* d)
{
  void* ret = (char*)b + 1;
  fprintf(out,"void* f(void*,double*,char*,Int*):(0x%p,0x%p,0x%p,0x%p)",a,b,c,d);
  fflush(out);
  return ret;
}

typedef struct { int x; } Int;

uchar uc1='a';
double d2=0.2;
char *str3="still here?";
Int I4={4};

int main (void)
{
  void* callback_code;
  void* callback_writable;

  ...

  void *vpr;

#if (!defined(DGTEST)) || DGTEST == 19 
    vpr = vp_vpdpcpsp(&uc1,&d2,str3,&I4);
    fprintf(out,"->0x%p\n",vpr);
    fflush(out);
    vpr = 0; clear_traces();
    ALLOC_CALLBACK();
    {
      ffi_type* argtypes[] = { &ffi_type_pointer, &ffi_type_pointer, &ffi_type_pointer, &ffi_type_pointer };
      ffi_cif cif;
      FFI_PREP_CIF(cif,argtypes,ffi_type_pointer);
      PREP_CALLBACK(cif,vp_vpdpcpsp_simulator,(void*)&vp_vpdpcpsp);
      vpr = ((void* (ABI_ATTR *) (void*,double*,char*,Int*)) callback_code) (&uc1,&d2,str3,&I4);
    }
    FREE_CALLBACK();
    fprintf(out,"->0x%p\n",vpr);
    fflush(out);
#endif

  ...

  return 0;
}
```

# 7. mixed_number_tests()

- DGTEST == 20

```c
void uc_ucsil_simulator (ffi_cif* cif, void* retp, /*const*/ void* /*const*/ *args, void* data)
{
  if (data != (void*)&uc_ucsil) { 
    fprintf(out,"wrong data for uc_ucsil\n"); 
    exit(1); 
  }
 
  {
    uchar a = *(unsigned char *)(*args++);
    ushort b = *(unsigned short *)(*args++);
    uint c = *(unsigned int *)(*args++);
    ulong d = *(unsigned long *)(*args++);
    uchar r = (uchar)-1;
    fprintf(out,"uchar f(uchar,ushort,uint,ulong):(%u,%u,%u,%lu)",a,b,c,d);
    fflush(out);
    *(ffi_arg *)retp = r;
  }
}

uchar ABI_ATTR uc_ucsil (uchar a, ushort b, uint c, ulong d)
{
  uchar r = (uchar)-1;
  fprintf(out,"uchar f(uchar,ushort,uint,ulong):(%u,%u,%u,%lu)",a,b,c,d);
  fflush(out);
  return r;
}

uchar uc1='a';
ushort us2=2;
uint ui3=3;
ulong ul4=4;

int main (void)
{
  void* callback_code;
  void* callback_writable;

  ...

  uchar ucr;

#if (!defined(DGTEST)) || DGTEST == 20
    ucr = uc_ucsil(uc1,us2,ui3,ul4);
    fprintf(out,"->%u\n",ucr);
    fflush(out);
    ucr = 0; clear_traces();
    ALLOC_CALLBACK();
    {
      ffi_type* argtypes[] = { &ffi_type_uchar, &ffi_type_ushort, &ffi_type_uint, &ffi_type_ulong };
      ffi_cif cif;
      FFI_PREP_CIF(cif,argtypes,ffi_type_uchar);
      PREP_CALLBACK(cif,uc_ucsil_simulator,(void*)&uc_ucsil);
      ucr = ((uchar (ABI_ATTR *) (uchar,ushort,uint,ulong)) callback_code) (uc1,us2,ui3,ul4);
    }
    FREE_CALLBACK();
    fprintf(out,"->%u\n",ucr);
    fflush(out);
#endif


  ...

  return 0;
}
```

# 8. small_structure_return_tests()

- DGTEST == 43

```c
typedef struct { char x1; } Size1;

Size1 Size1_1={'a'};

void S1_v_simulator (ffi_cif* cif, void* retp, /*const*/ void* /*const*/ *args, void* data)
{
  if (data != (void*)&S1_v) {
    fprintf(out,"wrong data for S1_v\n");
    exit(1);
  }
  
  {
    Size1 r = Size1_1;
    fprintf(out,"Size1 f(void):");
    fflush(out);
    *(Size1*)retp = r;
  }
}

Size1 ABI_ATTR S1_v (void)
{
  fprintf(out,"Size1 f(void):");
  fflush(out);
  return Size1_1;
}

int main (void)
{
  void* callback_code;
  void* callback_writable;

  ...


  /* small structure return tests */
#if (!defined(DGTEST)) || DGTEST == 43
  {
    Size1 r = S1_v();
    fprintf(out,"->{%c}\n",r.x1);
    fflush(out);
    memset(&r,0,sizeof(r)); clear_traces();
    ALLOC_CALLBACK();
    {
      ffi_type* ffi_type_Size1_elements[] = { &ffi_type_char, NULL };
      ffi_type ffi_type_Size1;
      ffi_type_Size1.type = FFI_TYPE_STRUCT;
      ffi_type_Size1.size = sizeof(Size1);
      ffi_type_Size1.alignment = alignof_slot(Size1);
      ffi_type_Size1.elements = ffi_type_Size1_elements;
      ffi_cif cif;
      FFI_PREP_CIF_NOARGS(cif,ffi_type_Size1);
      PREP_CALLBACK(cif,S1_v_simulator,(void*)&S1_v);
      r = ((Size1 (ABI_ATTR *) (void)) callback_code) ();
    }
    FREE_CALLBACK();
    fprintf(out,"->{%c}\n",r.x1);
    fflush(out);
  }
#endif

  ...

  return 0;
}
```

# 9. structure_tests()

- DGTEST == 53

```c
typedef struct { int x; } Int;

void I_III_simulator (ffi_cif* cif, void* retp, /*const*/ void* /*const*/ *args, void* data)
{
  if (data != (void*)&I_III) {
    fprintf(out,"wrong data for I_III\n");
    exit(1);
  }
  
  {
    Int a = *(Int*)(*args++);
    Int b = *(Int*)(*args++);
    Int c = *(Int*)(*args++);
    Int r;
    r.x = a.x + b.x + c.x;
    fprintf(out,"Int f(Int,Int,Int):({%d},{%d},{%d})",a.x,b.x,c.x);
    fflush(out);
    *(Int*)retp = r;
  }
}

Int ABI_ATTR I_III (Int a, Int b, Int c)
{
  Int r;
  r.x = a.x + b.x + c.x;
  fprintf(out,"Int f(Int,Int,Int):({%d},{%d},{%d})",a.x,b.x,c.x);
  fflush(out);
  return r;
}

Int I1={1}, I2={2}, I3={3};

int main (void)
{
  void* callback_code;
  void* callback_writable;

  ...

  Int Ir;

#if (!defined(DGTEST)) || DGTEST == 52
    Ir = I_III(I1,I2,I3);
    fprintf(out,"->{%d}\n",Ir.x);
    fflush(out);
    Ir.x = 0; clear_traces();
    ALLOC_CALLBACK();
    {
      ffi_type* ffi_type_Int_elements[] = { &ffi_type_sint, NULL };
      ffi_type ffi_type_Int;
      ffi_type_Int.type = FFI_TYPE_STRUCT;
      ffi_type_Int.size = sizeof(Int);
      ffi_type_Int.alignment = alignof_slot(Int);
      ffi_type_Int.elements = ffi_type_Int_elements;
      ffi_type* argtypes[] = { &ffi_type_Int, &ffi_type_Int, &ffi_type_Int };
      ffi_cif cif;
      FFI_PREP_CIF(cif,argtypes,ffi_type_Int);
      PREP_CALLBACK(cif,I_III_simulator,(void*)&I_III);
      Ir = ((Int (ABI_ATTR *) (Int,Int,Int)) callback_code) (I1,I2,I3);
    }
    FREE_CALLBACK();
    fprintf(out,"->{%d}\n",Ir.x);
    fflush(out);
#endif

  ...

  return 0;
}
```

# 10. gpargs_boundary_tests()

- DGTEST == 61

```c
typedef struct { long l1; long l2; long l3; long l4; } K;

void l_l0K_simulator (ffi_cif* cif, void* retp, /*const*/ void* /*const*/ *args, void* data)
{
  if (data != (void*)&l_l0K) {
    fprintf(out,"wrong data for l_l0K\n");
    exit(1);
  }
  
  {
    K b = *(K*)(*args++);
    long c = *(long*)(*args++);
    long r = b.l1 + b.l2 + b.l3 + b.l4 + c;
    fprintf(out,"long f(K,long):(%ld,%ld,%ld,%ld,%ld)",b.l1,b.l2,b.l3,b.l4,c);
    fflush(out);
    *(ffi_arg*)retp = r;
  }
}

long ABI_ATTR l_l0K (K b, long c)
{
  long r = b.l1 + b.l2 + b.l3 + b.l4 + c;
  fprintf(out,"long f(K,long):(%ld,%ld,%ld,%ld,%ld)",b.l1,b.l2,b.l3,b.l4,c);
  fflush(out);
  return r;
}

K K1={19,69,12,28};
long l9=9;

int main (void)
{
  void* callback_code;
  void* callback_writable;

  ...

  long lr;

#if (!defined(DGTEST)) || DGTEST == 60
    lr = l_l0K(K1,l9);
    fprintf(out,"->%ld\n",lr);
    fflush(out);
    lr = 0; clear_traces();
    ALLOC_CALLBACK();
    {
      ffi_type* argtypes[] = { &ffi_type_K, &ffi_type_slong };
      ffi_cif cif;
      FFI_PREP_CIF(cif,argtypes,ffi_type_slong);
      PREP_CALLBACK(cif,l_l0K_simulator,(void*)l_l0K);
      lr = ((long (ABI_ATTR *) (K,long)) callback_code) (K1,l9);
    }
    FREE_CALLBACK();
    fprintf(out,"->%ld\n",lr);
    fflush(out);
#endif


  ...

  return 0;
}
```
