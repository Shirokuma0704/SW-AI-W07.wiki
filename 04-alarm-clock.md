# 04. Alarm Clock — `timer_sleep()`을 바쁜 대기 없이

원문: [Alarm Clock](https://casys-kaist.github.io/pintos-kaist/project1/alarm_clock.html)
배점: 전체의 20% (테스트 6개) → [09-테스트-지도.md](09-테스트-지도)

## 할 일

`devices/timer.c`의 `timer_sleep()`을 **다시 구현**해요 (｀・ω・´)

```c
void timer_sleep (int64_t ticks);
```

- 지금 있는 구현도 동작은 해요. 그런데 **바쁜 대기**예요. 현재 시각을 확인하고 `thread_yield()`를 부르는 걸 시간이 될 때까지 계속 반복해요.
- 이걸 **바쁜 대기 없이** 바꾸는 게 과제예요.

## 요구사항

- 부른 스레드를 **최소** `ticks`만큼 시간이 지날 때까지 멈춰요.
- 시스템이 한가하지 않으면 정확히 `ticks` 뒤에 깨어날 필요는 없어요. **시간이 충분히 지나면 ready queue에 넣기만** 하면 돼요.
- 인자 단위는 **timer tick**이에요. 밀리초가 아니에요.
- 1초에 `TIMER_FREQ`번 tick이 와요. `devices/timer.h`에 있고 기본값은 **100**이에요. 바꾸면 테스트가 많이 깨지니까 바꾸지 말라고 해요.
- `timer_msleep()`, `timer_usleep()`, `timer_nsleep()`은 필요하면 알아서 `timer_sleep()`을 불러요. **고칠 필요 없어요.**

## 알아 두면 좋은 것

- alarm clock은 다음 프로젝트에는 필요 없어요. Project 4에서 쓸모가 있을 수는 있대요.
- 타이머 인터럽트가 잠든 스레드를 깨워야 하니까, **인터럽트 핸들러와 커널 스레드가 데이터를 같이 쓰는 상황**이에요. 이런 데이터를 어떻게 보호하라고 했는지는 [01-프로젝트1-개요.md](01-프로젝트1-개요)의 "동기화 원칙"에 있어요.
- 관련 FAQ: 타이머 값 오버플로는 신경 쓰지 않아도 돼요. 64비트라서 100 Hz로 약 29억 년 가요 → [07-FAQ.md](07-FAQ)
