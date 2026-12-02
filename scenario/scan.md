До отключения сессии:

hw3: 1 windows (created Thu Dec  3 01:48:54 2026) (attached)
2026-12-03 02:08:49 начало сценария: модель deepseek, раундов не больше 3
2026-12-03 02:08:49 раунд 1: generator начал
total 0
cat: bus/INDEX.md: No such file or directory

После перезапуска сессии:
hw3: 1 windows (created Thu Dec  3 01:48:54 2026) (attached)
2026-12-03 02:08:49 начало сценария: модель deepseek, раундов не больше 3
2026-12-03 02:08:49 раунд 1: generator начал
2026-12-03 02:28:50 раунд 1: generator закончил, код 0
2026-12-03 02:28:50 раунд 1: critic начал
2026-12-03 02:39:34 раунд 1: critic закончил, код 0
2026-12-03 02:39:34 раунд 1: критик отклонил черновик
2026-12-03 02:39:34 раунд 2: generator начал
2026-12-03 02:45:23 раунд 2: generator закончил, код 0
2026-12-03 02:45:23 раунд 2: critic начал
total 28
-rw-r--r-- 1 kiv kiv   247 Dec  3 02:45 INDEX.md
drwxr-xr-x 1 kiv kiv  4096 Dec  3 02:37 checks_round_1
drwxr-xr-x 1 kiv kiv  4096 Dec  3 02:47 checks_round_2
-rw-r--r-- 1 kiv kiv  6237 Dec  3 02:28 draft_1.md
-rw-r--r-- 1 kiv kiv 10685 Dec  3 02:45 draft_2.md
-rw-r--r-- 1 kiv kiv  5130 Dec  3 02:39 review_1.md
2026-12-03 02:28:50 | генератор | bus/draft_1.md | sha256 91e77f8cbe2dba00
2026-12-03 02:39:34 | критик | bus/review_1.md | sha256 c857eca59f1626d2
2026-12-03 02:45:23 | генератор | bus/draft_2.md | sha256 b8c70fb7020976dd