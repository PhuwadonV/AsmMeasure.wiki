# Asm
```asm
INCLUDELIB msvcrt.lib                   ; Visual C++ Runtime
INCLUDELIB legacy_stdio_definitions.lib ; #include <stdio.h>

AMOUNT EQU 64                           ; #define AMOUNT 64

printf PROTO                            ; int printf(char const* const _Format, ...);

.CONST
format DB "Result : %llu", 0Ah, 0       ; const char* format = "Result : %llu\n";

.CODE
main PROC                               ; int main()
    push rsi                            ; // preserve register rsi
    push rdi                            ; // preserve register rdi
    sub rsp, 32                         ; // reserve stack memory for rcx/rdx/r8/r9 home

    rdtscp                              ; // read timestamp
    lfence
    mov esi, eax
    mov edi, edx

    REPEAT AMOUNT
        add eax, eax
    ENDM

    rdtscp                              ; // read timestamp
    lfence
    shl rdi, 32
    shl rdx, 32
    or rdi, rsi
    or rdx, rax
    sub rdx, rdi

    mov rcx, OFFSET format              ; reinterpret_cast<unsigned long long>(format);
    call printf                         ; printf(reinterpret_cast<const char*>(rcx), rdx);

    xor eax, eax                        ; eax = 0;
    add rsp, 32                         ; // restore register rsp
    pop rdi                             ; // restore register rsi
    pop rsi                             ; // restore register rsi
    ret                                 ; return eax;
main ENDP

END
```
# Cpp
```cpp
#include <stdio.h>
#include <Windows.h>
#include <intrin.h>

#define AMOUNT 64

int printf(char const* const _Format, ...);

const char* format = "Result : %llu\n";

// Simulate Assembly : Begin
unsigned long long rax = 0;
unsigned long long rcx = 0;
unsigned long long rdx = 0;
unsigned long long rsi = 0;
unsigned long long rdi = 0;
unsigned int& eax = reinterpret_cast<unsigned int&>(rax);
unsigned int& ecx = reinterpret_cast<unsigned int&>(rcx);
unsigned int& edx = reinterpret_cast<unsigned int&>(rdx);
unsigned int& esi = reinterpret_cast<unsigned int&>(rsi);
unsigned int& edi = reinterpret_cast<unsigned int&>(rdi);
void rdtscp();
// Simulate Assembly : End

int main()
{
    //SetThreadAffinityMask(GetCurrentThread(), 1);
    //SetPriorityClass(GetCurrentProcess(), REALTIME_PRIORITY_CLASS);
    //SetThreadPriority(GetCurrentThread(), THREAD_PRIORITY_TIME_CRITICAL);

    rdtscp();
    _mm_lfence();
    esi = eax;
    edi = edx;

    rax += rax;
    rax += rax;
    rax += rax;
    rax += rax;

    rdtscp();
    _mm_lfence();
    rdi <<= 32;
    rdx <<= 32;
    rdi |= rsi;
    rdx |= rax;
    rdx -= rdi;

    rcx = reinterpret_cast<unsigned long long>(format);
    printf(reinterpret_cast<const char*>(rcx), rdx);

    eax = 0;
    return eax;
}

void rdtscp()
{
    rax = 0;
    rcx = 0;
    rdx = 0;
    const unsigned long long timestamp = __rdtscp(&ecx);
    eax = (timestamp & 0x00000000FFFFFFFF) >> 0;
    edx = (timestamp & 0xFFFFFFFF00000000) >> 32;
}
```