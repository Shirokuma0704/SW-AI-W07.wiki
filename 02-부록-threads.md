# 02. 부록 Threads — `struct thread`와 스레드 함수

원문: [Appendix: Threads](https://casys-kaist.github.io/pintos-kaist/appendix/threads.html)

## `struct thread`의 자리

`struct thread`는 `threads/thread.h`에 있어요. 과제에서 **멤버를 추가해야 하고, 기존 멤버를 바꾸거나 지워도 돼요.**

스레드 하나가 **4 kB 페이지 하나를 통째로** 써요. 아래쪽에 `struct thread`가, 위쪽에 커널 스택이 있어요. 스택은 위에서 아래로 자라요.

```
4 kB  +-----------------------------+
      |        kernel stack         |
      |             |               |
      |             v  아래로 자람   |
      |                             |
      +-----------------------------+  <- sizeof (struct thread)
      |  magic                      |
      |  intr_frame tf              |
      |  ...                        |
      |  status                     |
      |  tid                        |
0 kB  +-----------------------------+
```

여기서 두 가지가 따라 나와요 (￣^￣)ゞ

1. **`struct thread`가 너무 커지면 안 돼요.** 스택 자리가 줄어들어요. 1 kB보다 한참 작게 유지하라고 해요.
2. **스택도 너무 커지면 안 돼요.** 넘치면 아래의 `struct thread`를 덮어써요. 그래서 큰 배열을 지역 변수로 만들지 말고 `malloc()`이나 `palloc_get_page()`를 써요.

## 멤버

| 멤버 | 내용 |
|---|---|
| `tid_t tid` | 스레드 번호. 커널이 살아 있는 동안 겹치지 않아요. 기본은 1부터 하나씩 증가 |
| `enum thread_status status` | 상태 (아래 표) |
| `char name[16]` | 이름 |
| `struct intr_frame tf` | 문맥 전환용 레지스터와 스택 포인터 |
| `int priority` | 우선순위 0(`PRI_MIN`) ~ 63(`PRI_MAX`). **받은 코드는 우선순위를 무시해요.** Project 1에서 쓰게 만들어요 |
| `struct list_elem elem` | 리스트에 끼우는 고리. `ready_list`에도, 세마포어 대기 리스트에도 이걸로 들어가요. **준비 상태와 대기 상태는 동시에 될 수 없어서 하나로 두 역할을 해요** |
| `uint64_t *pml4` | Project 2부터 써요 (페이지 테이블) |
| `unsigned magic` | 항상 `THREAD_MAGIC`. 스택이 넘쳐서 이 값이 바뀌면 `thread_current()`의 검사에 걸려요. **새 멤버를 추가해도 `magic`은 맨 끝에 두라**고 해요 |

### 상태 4개

| 상태 | 뜻 |
|---|---|
| `THREAD_RUNNING` | 지금 도는 중. 딱 하나예요. `thread_current()`가 이걸 돌려줘요 |
| `THREAD_READY` | 돌 준비가 됐지만 지금은 안 도는 중. **`ready_list`**(이중 연결 리스트)에 들어 있어요 |
| `THREAD_BLOCKED` | 무언가(락, 인터럽트 등)를 기다리는 중. `thread_unblock()`으로 READY가 될 때까지 스케줄 안 돼요 |
| `THREAD_DYING` | 다음 스레드로 바뀐 뒤 스케줄러가 지워요 |

BLOCKED는 직접 다루기보다 **동기화 도구(세마포어 등)를 거쳐서** 들어가고 나오는 게 편하다고 해요. 블록된 스레드가 무엇을 기다리는지 미리 알 방법은 없고, backtrace가 도움이 돼요.

## 스레드 함수

| 함수 | 하는 일 |
|---|---|
| `thread_init()` | `main()`이 불러요. 첫 스레드의 `struct thread`를 만들어요. 이게 불리기 전엔 `thread_current()`가 실패해요 |
| `thread_start()` | 스케줄러 시작. idle 스레드를 만들고 인터럽트를 켜요. 스케줄러는 타이머 인터럽트에서 돌아올 때 돌아요 |
| `thread_tick()` | **타이머 인터럽트가 tick마다 불러요.** 통계를 세고, 타임 슬라이스가 끝나면 스케줄러를 깨워요 |
| `thread_create(name, priority, func, aux)` | 페이지를 받아 `struct thread`와 스택을 준비해요. **BLOCKED로 만들었다가 돌려주기 직전에 unblock**해요 |
| `thread_block()` | 지금 스레드를 RUNNING → BLOCKED로. `thread_unblock()`이 불릴 때까지 다시 안 돌아요. 너무 저수준이라 동기화 도구를 쓰는 게 낫다고 해요 |
| `thread_unblock(t)` | BLOCKED인 `t`를 READY로. 기다리던 일이 생겼을 때 불러요 |
| `thread_current()` / `thread_tid()` / `thread_name()` | 지금 스레드 / 그 tid / 그 이름 |
| `thread_exit()` | 지금 스레드 종료. 돌아오지 않아요 |
| `thread_yield()` | CPU를 스케줄러에 양보해요. **다음으로 고른 게 다시 자기일 수도 있어요** |
| `thread_get_priority()` / `thread_set_priority()` | 뼈대만 있어요 → [05](05-priority-scheduling) |
| `thread_get_nice()` 등 4개 | advanced scheduler용 뼈대 → [06](06-advanced-scheduler) |
