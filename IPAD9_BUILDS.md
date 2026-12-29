# iPad 9 (iPad12,1 / iPadOS 27.2.1 / 24B156) — журнал сборок форка

Ветка: `ipad9-patch` (от тега v1.0.40, коммит 2c32e86c).
Цель: полустабильный kernel R/W (lara-f2 ANE F2) + деблот на непроверенном железе.

## Базовые патчи ветки

| Коммит | Что |
|---|---|
| c10eaef | kread64 → kread64_once + ретраи ×3 (usleep 100ms) — лечит транзиентные отказы ANE model-loads при серийных kread (главный убийца инициализации на iPad 9) |
| e8bae29 | CI: runs-on macos-26 → macos-26-intel (ARM-раннеры = capacity-cancel; -large = платные) |
| d4815cc3 | OTA: фолбэк на ota_apply_via_launchd_rc при фейле VFS-пути (VFS не даёт /var/db — seed-расширение покрывает только /var/mobile) |

## Сборки

| # | Run | Статус | Патчи на борту | Артефакт | Статус на устройстве |
|---|---|---|---|---|---|
| 1 | 52396783719 | ❌ cancelled (нет ARM-раннера, 15 мин в очереди) | kread-retry | — | — |
| 2 | 52399428756 | ❌ «macos-14-us-xl not supported» | + CI Intel-попытка | — | — |
| 3 | 52399619496 | ✅ success (25 мин) | kread-retry, CI=intel | release-ipa sha256 457d11bf…65896 | **ЭКСПЛОЙТ ПРОШЁЛ** (base 0xfffffff0413f4000, slide 0x3a3f0000, selftest PASS). Screen Time отключён (persist). OTA fail — причина найдена: нет launchd-фолбэка |
| 4 | 52406498752 | ✅ success (18 мин) | kread-retry + OTA launchd-fallback | lara-v1.0.40-ipad9-build4.ipa sha256 2216caf2…93e37 | установлена, ждёт теста OTA |

## Карта отказов на iPad 9 (важно для итераций)

- v2.0.4-terminus / v1.1.3 — краш приложения на Run (A13-баг линии 1.1.x + регрессия terminus; mейнтейнер советовал «try v2.0.3» — он байт-идентичен v2.0.4).
- v1.1.0 — паника ядра на Run.
- v1.0.40 (сток) — «exploit initialization failed»: транзиентные отказы kread в proc-walk лечатся ретраями (патч c10eaef) — ПОДТВЕРЖДЕНО.
- SBX: bucket0 read-write узла нет → seed-фолбэк даёт /var/mobile (Screen Time работает), /var/db нет → OTA требует launchd-RC путь (патч d4815cc3).
- Профиль нужен с lara-f2-profiles.pages.dev (РФ без VPN = timeouts, негативный кэш лечится «Fetch Signed Profile»).


## Сборки 5-8 (ночь 29→30.12)

| # | Run | Статус | Патчи | Артефакт | Примечание |
|---|---|---|---|---|---|
| 5 | 52474517815 | ✅ но артефакт несвежий (=бинар №3, md5 5a0ba033) | + RC-авторетраи | — | брак CI |
| 6 | 52477524688 | ✅ чистая DerivedData, всё ещё без ota-патчей | + clean build_ipa.sh (f1ba621a) | — | брак CI |
| 7 | 52480748121 | ✅ проба: компиляция ветки честная | PROBE-OTA/ST-4711 (этим коммитом затёрли ota-патчи) | — | диагноз |
| 8 | 52483985046 | ✅ success (18 мин) | ВСЕ: kread-retry + OTA launchd-fallback + RC-авторетраи ×5 + пробы | lara-v1.0.40-ipad9-build8.ipa, sha256 2b18b8a7…bfa7c | **ФИНАЛЬНАЯ — отдана владельцу** |

## Урок 29.12
1. contents-API патчи правят файл только внутри payload — локальный клон синхронизировать сразу, иначе следующий коммит из клона затирает правки (случилось с №2/№3 при probe-коммите).
2. Артефакты Actions могут быть несвежими (№5 = байты №3) — патч-маркеры проверять сырым `grep -ac` по распакованному бинару, не верить номеру рана.
