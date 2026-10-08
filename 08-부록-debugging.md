# 08. 부록 Debugging Tools — 막혔을 때 꺼내는 도구들

원문: [Appendix: Debugging Tools](https://casys-kaist.github.io/pintos-kaist/appendix/debugging_tools.html)

Project1 Introduction이 "이해 안 되는 버그를 만나면 이 부록을 다시 읽고, 특히 backtrace를 보라"고 했어요 (ᐡ•ﻌ•ᐡ)

## printf

- Pintos의 `printf()`는 **커널 스레드든 인터럽트 핸들러든, 락을 뭘 잡고 있든** 거의 어디서나 부를 수 있어요.
- 값 보기뿐 아니라 **어디서 망가지는지 찾는 데** 좋아요. 의심 구간에 서로 다른 문자열을 뿌려 두고, 어디까지 찍히는지 보면서 구간을 좁혀 가요. 이분 탐색이랑 같아요.

## ASSERT

- `<debug.h>`의 `ASSERT(식)`. 식이 거짓이면 **커널 패닉**이 나고, 실패한 식·파일·줄 번호·backtrace를 찍어 줘요.
- 함수 첫머리에서 인자 검사, 반복문 불변식 검사에 특히 좋대요.
- 주의: 지역 변수 초기화는 ASSERT보다 **먼저** 실행돼요. 초기화 식에서 인자가 유효하다고 가정하면 안 돼요.

## 함수 속성 매크로 (`<debug.h>`)

| 매크로 | 뜻 |
|---|---|
| `UNUSED` | 안 쓸 수도 있는 인자. 경고를 꺼요 |
| `NO_RETURN` | 돌아오지 않는 함수 |
| `NO_INLINE` | 인라인 금지. backtrace를 읽기 좋게 할 때 가끔 써요 |
| `PRINTF_FORMAT(format, first)` | printf 형식 인자 검사를 켜요 |

## Backtrace

- 커널이 패닉하면 **호출 경로를 16진수 주소 목록**으로 찍어요. `debug_backtrace()`로 아무 데서나 찍을 수도 있고, `debug_backtrace_all()`은 모든 스레드 것을 찍어요.
- 주소를 함수 이름과 줄 번호로 바꾸는 도구가 `backtrace`예요 (레포의 `pintos/utils/backtrace`).

```bash
backtrace kernel.o 0x800426eff 0x8004202fb 0x80042dc22
```

첫 인자는 `kernel.o`, 나머지는 `0x`가 붙은 주소들이에요.

- 결과가 말이 안 되면 (A 위에 B가 있는데 B가 A를 안 부르는 경우) → **커널 스레드 스택이 망가졌다**는 신호예요. backtrace는 스택에서 읽어 오니까요. 아니면 넘긴 `kernel.o`가 패닉 난 커널과 다른 빌드일 수도 있어요.
- 망가지지 않아도 헷갈릴 수 있어요.
  - **꼬리 호출**: 마지막에 다른 함수를 부르고 끝나는 함수는 backtrace에서 빠질 수 있어요.
  - **돌아오지 않는 함수**: A가 돌아오지 않는 B를 부르면, A 대신 **메모리상 A 바로 다음 함수 C**가 보일 수 있어요. threads 프로젝트의 테스트 실패 backtrace에서 흔하대요 (`fail()` 대신 `pass()`가 보이는 그거예요 → [07-FAQ.md](07-FAQ))
- `KERN_BASE`보다 낮은 주소는 커널이 아니라 유저 프로그램 쪽이에요 (Project 2부터).

## GDB

터미널 두 개를 써요.

```bash
pintos --gdb -- run mytest
```

```bash
gdb kernel.o
```

두 번째 터미널의 gdb 안에서 아래를 입력해요.

```
target remote localhost:1234
```

- 이제 QEMU에 붙었어요. `c`를 치면 BIOS → Pintos 순서로 평소처럼 돌아요. `Ctrl+C`로 아무 때나 멈출 수 있어요.

| 명령 | 하는 일 |
|---|---|
| `c` | 계속 실행 (Ctrl+C나 다음 브레이크포인트까지) |
| `break 함수` / `break 파일:줄` / `break 0x주소` | 브레이크포인트. `break main`이면 Pintos 시작할 때 멈춰요 |
| `p 식` | 식의 값. **함수 호출이 들어 있으면 실제로 실행돼요** (주의) |
| `l 0x주소` | 그 주소 근처 코드 |
| `bt` | backtrace |
| `p/a 0x주소` | 그 주소에 있는 함수·변수 이름 |
| `disassemble 함수` | 역어셈블 |

- 원문 팁: pwndbg 같은 gdb 스크립트를 깔면 편하대요.
- gdb가 이상하게 굴면, 내 수정 코드의 버그이거나 에뮬레이터·gdb 쪽 버그일 가능성이 높다고 해요. 원래 Pintos 코드 버그일 가능성은 낮지만 0은 아니래요.

> 덧붙임 (정글 README): 정글 Docker는 VS Code에서 F5로 시작하는 통합 디버깅을 **지원하지 않아요.** 위처럼 gdb를 직접 쓰래요.

## Triple fault — 무한 재부팅될 때

- CPU 예외 핸들러를 못 부르면 double fault 핸들러를 부르고, 그것도 안 되면 **triple fault**예요. CPU가 바로 리셋돼요.
- **기계가 무한히 재부팅되면** triple fault일 가능성이 커요. printf가 준비되기 전에 터질 수도 있어서 printf도 못 써요.
- 방법: 코드 어딘가에 무한 반복 `for (;;);`을 넣고 다시 돌려요.
  - 멈춰서 안 재부팅됨 → 문제는 **그 뒤**에 있어요. 반복문을 뒤로 옮겨요.
  - 계속 재부팅됨 → 문제는 **그 앞**에 있어요. 반복문을 앞으로 옮겨요.
- 이분 탐색처럼 옮기면 몇 분 안에 찾는대요 (ง'̀-'́)ง

## 팁: `0xcc`를 보면

- `palloc.c`와 `malloc.c`는 해제할 때 메모리를 전부 `0xcc`로 채워요.
- 그래서 `0xcccccccc` 같은 포인터를 역참조하려 했다면 → **이미 해제한 메모리를 다시 쓰는 중**일 가능성이 커요.
- `0xcc`는 "인터럽트 3 호출" 명령이기도 해요. `Interrupt 0x03 (#BP Breakpoint Exception)`이 나면 해제된 페이지나 블록의 코드를 실행하려 한 거예요.
