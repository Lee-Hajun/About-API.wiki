# **Win32 API Organize information**

**How?**
- Action : 어떤 용도로 쓰이기 위해 만들어 졌는지(기능)
- How to use : 쓰는 방법
- Frequently used method : 어떤 용도로 많이 쓰이고 있는지
- Inside the function : 내부 모양

Index/Contents
------------------------------------------
## **Title**
> **Action**

> **How to use**

>> Syntax

>> Return value

>> Parameters

> **Frequently used method**

> **Inside the function**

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
> **Action**

* Retrieves the command-line string for the current process.

> **How to use**

>> Syntax

    LPSTR GetCommandLineA();

>> Return value

    The return value is a pointer to the command-line string for the current process.

>> Parameters

> **Frequently used method**

> **Inside the function**

------------------------------------------
## **MessageBox**
> **Action**

* 시스템 아이콘, 일련의 단추, 상태 또는 오류 정보와 같은 간단한 응용 프로그램별 메시지가 포함된 모달 대화 상자를 표시합니다. 메시지 상자는 사용자가 클릭한 버튼을 나타내는 정수 값을 반환합니다.

> **How to use**

>> Syntax

    int MessageBox(
        [in, optional] HWND    hWnd,
        [in, optional] LPCTSTR lpText,
        [in, optional] LPCTSTR lpCaption,
        [in]           UINT    uType
    );

>> Return value

    Return Type: int (success => ok(ture), fail => cancle(0(false)))

>> Parameters

`[in, optional] HWND    hWnd`

* 생성할 메시지 상자의 소유자 창에 대한 핸들입니다. 이 매개변수가 NULL 이면 메시지 상자에는 소유자 창이 없습니다.

`[in, optional] LPCTSTR lpText`

* 표시할 메시지입니다. 문자열이 둘 이상의 줄로 구성된 경우 캐리지 리턴 및/또는 각 줄 사이에 줄 바꿈 문자를 사용하여 줄을 구분할 수 있습니다.

`[in, optional] LPCTSTR lpCaption`

* 대화 상자 제목입니다. 이 매개변수가 NULL 이면 기본 제목은 Error 입니다.

`[in]           UINT    uType`

* 대화 상자의 내용과 동작입니다. 이 매개변수는 플래그 그룹의 플래그 조합으로 될 수 있습니다.

> **Frequently used method**

> **Inside the function**

------------------------------------------
## **MessageBeep**
> **Action**

* 파형 사운드를 재생합니다. 

> **How to use**

>> Syntax

    BOOL MessageBeep(
        [in] UINT uType
    );

>> Return value

>> Parameters

`[in] uType`

* 재생할 사운드입니다.

> **Frequently used method**

> **Inside the function**

------------------------------------------
## **GetSystemMetrics**
> **Action**

* 지정된 시스템 메트릭 또는 시스템 구성 설정 검색, 즉 그림을 그릴 수 있는 창(픽셀단위)을 띄운다.

> **How to use**

>> Syntax

    int GetSystemMetrics(
        [in] int nIndex
    );

>> Return value

>> Parameters

`[in] int nIndex`

* 높이, 너비, 설정값 등을 인자값으로 받는다.

> **Frequently used method**

> **Inside the function**

------------------------------------------
## **timeGetTime**
> **Action**

* timeGetTime 함수는 시스템 시간을 밀리초 단위로 검색합니다. 시스템 시간은 Windows가 시작된 이후 경과된 시간입니다.

> **How to use**

>> Syntax

    DWORD timeGetTime();

>> Return value

* 시스템 시간을 밀리초 단위로 반환

>> Parameters

> **Frequently used method**

> **Inside the function**

------------------------------------------