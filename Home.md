# PintOS 위키 (KAIST 문서 정리)

KAIST Pintos 문서 중 **Project 1: Threads**에 필요한 쪽만 한국어로 정리했어요 (｡•̀ᴗ-)✧
원문을 그대로 옮긴 번역이 아니라 **요약**이에요. 처음엔 여기서 감을 잡고, 중요한 건 원문에서 직접 확인하는 용도예요.

- 원문: https://casys-kaist.github.io/pintos-kaist/
- 정리한 날: 2026-10-08 (Week6 마지막 날 밤)
- 문서 밖 내용(정글 Docker 이야기, 레포에서 직접 센 숫자 등)은 `> 덧붙임` 상자에 따로 적었어요. 원문 요약이랑 섞이지 않게요.

## 읽는 순서

번호가 곧 추천 읽기 순서예요. Project1 Introduction이 "스레드 시스템 먼저 이해하고, 부록 Synchronization은 과제 설명 전에 훑어라"라고 순서를 정해 줘서 그대로 따랐어요.

| 파일 | 원문 쪽 | 한 줄 요약 |
|---|---|---|
| [00-시작하기.md](00-시작하기) | Getting Started, Grading | 빌드·실행·테스트 명령, 채점 비중 |
| [01-프로젝트1-개요.md](01-프로젝트1-개요) | Project1 Introduction | 무엇을 하는 과제인지, 소스 파일 지도, 동기화 원칙 |
| [02-부록-threads.md](02-부록-threads) | Appendix: Threads | `struct thread`, 상태 4개, 스레드 함수들 |
| [03-부록-synchronization.md](03-부록-synchronization) | Appendix: Synchronization | 인터럽트 끄기, 세마포어, 락, 모니터, barrier |
| [04-alarm-clock.md](04-alarm-clock) | Alarm Clock | `timer_sleep()`을 바쁜 대기 없이 |
| [05-priority-scheduling.md](05-priority-scheduling) | Priority Scheduling | 우선순위 스케줄링 + 우선순위 기부(donation) |
| [06-advanced-scheduler.md](06-advanced-scheduler) | Advanced Scheduler | MLFQS, nice/recent_cpu/load_avg, 고정소수점 |
| [07-FAQ.md](07-FAQ) | Project1 FAQ | 질문 21개를 한 줄씩 |
| [08-부록-debugging.md](08-부록-debugging) | Appendix: Debugging Tools | printf, ASSERT, backtrace, GDB, triple fault |
| [09-테스트-지도.md](09-테스트-지도) | (레포 `tests/threads`) | 테스트 27개, 배점, 각 테스트가 확인하는 것 |

## 숫자로 보는 Project 1

```
테스트          27개  = alarm 6 + priority 12 + mlfqs 9
채점 비중        alarm 20% · priority 50% · mlfqs 30%
모범 답안 크기   파일 6개, +330 / -12 줄
고칠 곳         devices/timer.c, threads/thread.c, threads/synch.c, 헤더 3개
```

모범 답안 크기는 FAQ에 나와 있어요. 테스트 개수와 비중은 레포의 `tests/threads/Make.tests`, `Grading`, `Rubric.*` 파일을 직접 세서 적었어요.
