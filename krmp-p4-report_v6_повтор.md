# KRMP — заход A: оконные метрики, два прогона (200 --move и 200 в покое)

Коммит: оконная шапка loadtest + тест окна (`packages/core/test/tick.test.ts`).
lint/typecheck чисто, core unit 40 (все 82 по монорепо не перезапускал).

## Что включено (п.1 захода A)
- `/health` → `zones[].tick.window` = `{actualHz5s, simRate5s, lateTicks5s, ticksDropped5s}`
  (скользящее 5 с); накопительные `actualHz/simRate/lateTicks/ticksDropped` остались.
- `/health` → `mem {heapUsedMb, rssMb}`; `zones[].net.viewOpAvgUs / viewOpMsTotal`.
- `loadtest` в `health_steady` теперь печатает `window`, `viewOpAvgUs`, `viewOpMsTotal`,
  `heapUsedMb`.
- Тест окна (п.8): окно скользит (через 6 с после фриза ticksDropped5s = 0,
  simRate5s ≈ 1.0), накопительный simRate остаётся < 1 — зафиксировано как норма.

## Заход A: два прогона, конфиг и код не менялись (LOD: NEAR 30 / FAR 120 / far 80 тиков)

| показатель | 200 --move 60 с | 200 без движения 60 с |
| --- | --- | --- |
| подключилось / отказов | 200/200 / 0 | 200/200 / 0 |
| трафик, Б/с на клиента | 2 734 | 854 |
| **actualHz5s** | **20.00** | **20.01** |
| **simRate5s** | **1.0101** | **1.0105** |
| **lateTicks5s** (в окне 5 с) | 31 | 0 |
| **ticksDropped5s** | 0 | 0 |
| **viewOpAvgUs** (одна add/remove) | 13 мкс | 14 мкс |
| viewOpMsTotal за прогон | 2 728 мс | 3 503 мс |
| **heapUsedMb** | 42.4 | 44.8 |
| tick p95 / max (окно /health) | 3.18 / 34.6 мс | 2.14 / 17.4 мс |
| RTT steady p95 | 149 мс | 2 мс |
| protocol_errors | 0 | 0 |

Логи: `loadtest-window-move.log`, `loadtest-window-idle.log` (в repo-хост и вложения).

## Чтение цифр (ответ на вопрос «что съедает CPU вне тика»)
1. `simRate5s` = 1.01 в обоих прогонах → в steady мир идёт ровно 20 Гц; прежние
   `simRate 0.85 / actualHz 15–17` были накопительными (рампа). R5 закрыт цифрой.
2. Гипотеза «110 FAR add/remove = ре-энкод» цифрой НЕ подтверждается как основной
   пожиратель: одна view-операция — 13–14 мкс, за весь прогон view-операции
   суммарно 2.7–3.5 с CPU (≈3 % ядра за ~110 с). Ре-энкод, если он есть, происходит
   на патче (в serialize), а не в момент add/remove — нужен `patchMsTotal/patchCount`
   (п.3 захода B).
3. В движении ещё есть джиттер: `lateTicks5s` 31 из ~100 тиков в 5-секундном окне
   (≈6 тиков/с опаздывают >50 мс) при том, что tick p95 3.18 мс и dropped 0.
   То есть тик-обработчик дешёвый, а задержка — вне тика (кодирование/рассылка или
   CPU-конкуренция клиента: 22.9 % ядра клиента на том же ядре).
4. В покое: lateTicks5s 0, RTT steady p95 2 мс, трафик 854 Б/с — эталон.

Дальше по плану захода B — начну с п.3 (patchMsTotal/patchCount + gcMs), потом FAR
вне @view() (п.4) и остальное.
