# KRMP — короткий отчёт по состоянию (2026-12-31)

## Сделано и принято
- Фаза 2 netcode: schema-состояние (протокол v2), LOD NEAR 30 / FAR 120 / far 80 тиков, server-side StateView.
- Оконные метрики /health: window{actualHz5s, simRate5s, lateTicks5s, ticksDropped5s}, mem{heapUsedMb}, net.viewOpAvgUs/viewOpMsTotal,
  perf{loopLagMs1s, patchMsTotal/patchCount, gcMs, cpuMsPerClientSec}. Тест окна 5 с.
- Замеры (1 vCPU, 200 --move 60 с): трафик 2 725–2 826 Б/с, actualHz5s 20.00, simRate5s 1.01, tick p95 3.2 мс,
  heap 42.4 МБ, viewOpAvgUs 13 мкс. С пиннингом (сервер CPU1, клиент CPU0+nice19): RTT 62 мс, lateTicks5s 0 → джиттер = конкуренция за ядро.
- cpuMsPerClientSec = 2.591 (A) / 2.861 (A') → clientsPerCore 350 (100 % ядра) = 175 на 50 %.
- Генератор: счётчики sends_by_type, sends_per_bot_per_sec, max_moves_per_bot_per_sec (+after_2s, bot_seconds_with_3plus),
  защита от залпов, ping 1/с, nextMoveAt = now + interval.
- Контент: zones.json maxClients 200, maxInstances 6, instanceMode fill-first, spawnMode scatter,
  perf.cpuMsPerClientSec 2.861 (единственный источник ёмкости). CLIENTS_PER_NODE удалён из конфига.
- Ёмкость: readEffectiveVcpu() из cgroup cpu.max (1 vCPU при nproc=2), clientsPerNodeByCpu = порог×vCPU×1000/мс,
  roomsPerNode = floor(кап/maxClients). Тесты: 2 vCPU/0.6/200 → 419 → 2 комнаты; 1 vCPU → 209 → 1 комната.
- Валидация старта: maxClients > ёмкость → сервер не стартует («ёмкость ноды N < maxClients M»).
- ADR 0005 (один файл krmp-adr-0005-sharding.md): 350/ядро, 1000 игроков = 2.86 ядра → 3 рабочих ноды × 2 vCPU + 1 резерв,
  200×2.861 = 57 % ядра на комнату, порог 60 %, раскладка 400/400/200 = 57/57/29 %. Коды 4107–4111 в constants + тест.
- M1 шаг 1 принят; контракт POST /zones/:zoneId/join зафиксирован (krmp-m1-gateway-contract.md).

## Не сделано
- M1 шаг 2: apps/gateway (код), Redis presence (в контейнере Redis нет), тест гонки двух /join.
- Хвост 2: roomId "city#N" через INCR krmp:zone:<zoneId>:seq в metadata; roomsPerNode по metadata ноды; dev-fallback без Redis.
- Хвост 3: spawnMode scatter (point-in-polygon, фиксированный seed) — перенесён за M1.
- Шаги 3–7 M1: onAuth по брони, коды в обработке, loadtest --cluster 400 через gateway, compose + RUNBOOK.
- R6 (movespersec 1000±2 %, max msgs/bot/sec ≤ 2) — не подтверждён прогоном; 300 клиентов на 1 vCPU — перегруз стенда.
- Гипотеза «FAR ≈ 36 % CPU» (прогон C без FAR) — не проверена. loopLag 1 мс и patchMs через broadcastPatch() — в M1.
- Доставка в Centralid/Ty/Host/Huny — нет git-доступа, файлы только вложениями и в /opt/workspace/urepo.

## Ограничения стенда
1 vCPU (cgroup), публичного IP нет (AGENTHERE_PUBLIC_IP не задан), Redis не установлен.
Честный MAX tick / RTT на свободном ядре не снимался; зафиксировано: 1 vCPU с пиннингом — RTT 62 мс, lateTicks5s 0.
