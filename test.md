# **Win32 API Organize information**

**How?**
- Purpose : 어떤 용도로 쓰이기 위해 만들어 졌는지
- How to use : 쓰는 방법
- Frequently used method : 어떤 용도로 많이 쓰이고 있는지
- Inside the function : 내부 모양

skel
------------------------------------------
### Purpose
### How to use
#### Syntax
#### Return value
### Frequently used method
### Inside the function
------------------------------------------

**referance**
------------------------------------------
    
    define from windef.h
    #define CONST               const

    typedef unsigned char     BYTE;
    typedef BYTE *               LPBYTE;
    typedef unsigned short    WORD;
    typedef unsigned short    USHORT;
    typedef WORD *             LPWORD;
    typedef int                    INT;
    typedef int *                  LPINT;
    typedef unsigned int        UINT;
    typedef unsigned long     ULONG;
    typedef long *               LPLONG;
    typedef unsigned long     DWORD;
    typedef DWORD *           LPDWORD;
    typedef void *                LPVOID;
    typedef CONST void *      LPCVOID;
    typedef int                     BOOL;
    typedef BOOL  *              LPBOOL;
    typedef float                   FLOAT;
    typedef UINT_PTR            WPARAM;
    typedef LONG_PTR           LPARAM;
    typedef LONG_PTR           LRESULT;

    #define FALSE                 0
    #define TRUE                  1

------------------------------------------

    typedef struct tagRECT
    {
        LONG    left;
        LONG    top;
        LONG    right;
        LONG    bottom;
    } RECT, *PRECT, NEAR *NPRECT, FAR *LPRECT;


    typedef struct tagPOINT
    {
        LONG  x;
        LONG  y;
    } POINT, *PPOINT, NEAR *NPPOINT, FAR *LPPOINT;


    typedef struct tagSIZE
    {
        LONG        cx;
        LONG        cy;
    } SIZE, *PSIZE, *LPSIZE;


    typedef void *                 HANDLE;
    #define DECLARE_HANDLE(name) struct name##__{int unused;}; typedef struct name##__ *name
    DECLARE_HANDLE            (HWND); 
    DECLARE_HANDLE            (HDC);

------------------------------------------

## **GetCommandLineA**
### Purpose
 Retrieves the command-line string for the current process.

### **How to use**
#### Syntax
    LPSTR GetCommandLineA();

#### Return value
    The return value is a pointer to the command-line string for the current process.

### Frequently used method

### Inside the function