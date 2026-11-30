# Current 0.2 distribution scope

For the current native candidate use V02_BOUNDARY.md and the actual corresponding
source/ELF closure in docs/v02/LICENSING_IMPLEMENTATION.md. Only confirmed original
application contributions have an additional native distribution option. Existing
0.1 GPL grants remain intact. The native application uses the replaceable LGPL
DiscretePower/PQ library and separate GPL node; it also needs system libcrypto
and SQLite. Binary packages retain collected third-party source notices and
Boost/OpenSSL distribution copyright records. Paragraphs below describe earlier
stages and their original GPL distribution; they do not override this map.

# Лицензии и происхождение

Новый код Le0xMiner помечен `GPL-3.0-or-later`. Исходный корневой `LICENSE` Discrete сохранён как `LICENSE` и `licenses/Discrete-LICENSE` без изменений; он содержит GPL v3. В заголовках выбранных consensus/PQ-файлов Discrete указана LGPL v3 or later. Оба текста сохранены (`GPL-3.0.txt`, `LGPL-3.0.txt`); исходные уведомления не удалялись. Корневая GPL и per-file LGPL/BSD/MIT условия учитываются вместе; уведомления и права сторонних авторов не переоформляются.

- Discrete/Karbo/CryptoNote/Bytecoin: copyright и условия находятся в каждом перенесённом файле; источник зафиксирован в `docs/PROVENANCE.md`.
- yespower/yescrypt и адаптация Karbo: BSD-подобные условия и уведомления Colin Percival/Alexander Peslyak/The Karbo developers сохранены в `third_party/discrete/crypto/yespower.{c,h}`. `sysendian.h` и остальные crypto-файлы сохраняют собственные условия.
- BLAKE: исходные файлы сохранены дословно, включая ссылку на reference code. Отсутствие header не использовалось как разрешение: reference автора Jean-Philippe Aumasson опубликован под CC0, текст сохранён в BLAKE-CC0.txt; BSD notice исходной линии Monero — Monero-BLAKE-notice.txt. Discrete/Karbo дополнения продолжают покрываться исходной GPL/LGPL и уведомлениями upstream. Проверка/ссылки — AUDIT_20261117.md.
- liboqs: MIT, `third_party/liboqs/LICENSE.txt`; дополнительные лицензии встроенных реализаций ML-DSA/ML-KEM сохранены в их подкаталогах. Discrete-патч детерминированного keygen описан в `third_party/liboqs/UPSTREAM.md`.
- Исторические `search.py`, тест поиска и PWX round helpers восстановлены из переданного пользователем архива; отдельной лицензии в этих файлах нет. Новые изменения в этом проекте распространяются под лицензией Le0xMiner; 2026-11-17 владелец проекта подтвердил авторство оригинальных Le0xMiner/Codex дополнений и разрешил GPL-3.0-or-later. Точные файлы/SHA256 — RESEARCH_CONTRIBUTIONS.json; исходные BSD/GPL/LGPL условия производных фрагментов сохраняются.
- GCC, CMake, Ninja, Python и Boost используются как внешние инструменты/зависимости воспроизведения; их бинарники в Git не включены. Чистый runtime Le0xMiner не требует Boost или OpenSSL, SHAKE/ML-DSA обеспечивает vendored liboqs.

Все лицензии liboqs сохранены вместе с исходниками; полный список точных импортов и SHA256 — `docs/IMPORT_MANIFEST.json`. Репозиторий локальный, публикация и поставка бинарников ещё не выполнялись.


Полный SOLO runtime добавлен из того же Discrete commit в `third_party/discrete-node/`; оригинальный LICENSE и уведомления каждого файла сохранены. Его CryptoNote/Karbo/Discrete/miniupnpc/LMDB/gtest/ChaCha20-Poly1305 и прочие встроенные компоненты сохраняют свои исходные условия в том же дереве. Повторный liboqs заменён ссылкой на уже включённый неизменённый snapshot. Состав pinned файлов зафиксирован в `node/UPSTREAM_MANIFEST.json`.


POOL добавляет восемь verbatim файлов из того же upstream (PQ seed/KEM/address и Common JSON). Все исходные заголовки сохранены, SHA256 добавлены в IMPORT_MANIFEST.json. Clean-room Stratum backend, glue и offline devfee model — GPL-3.0-or-later; код закрытых совместимых майнеров не использован. Нет новых распространяемых бинарных зависимостей. Разрешение владельца для оригинальных research additions записано в RESEARCH_CONTRIBUTIONS.json; это не присвоение прав на сторонний код.


Runtime orchestrator, durable ledger, ActiveClock/lease glue и новые тесты написаны в этом проекте, GPL-3.0-or-later. SQLite используется через стандартный Python sqlite3; новые third-party исходники/бинарники не добавлялись. Валидатор публичного address реализует формат, сверенный с уже включённым официальным PqAddress.cpp и native decoder. Публичный payout предоставлен владельцем для конфигурации; секретные wallet материалы не импортировались.

Binary distribution adds no new vendored algorithm. The package retains all source-header license notices in THIRD_PARTY_NOTICES.txt, bundled license texts and the build system's Boost/OpenSSL copyright/license records for statically linked dependencies. A matching exact-commit corresponding-source archive accompanies each binary archive, with the original manifests, patches and build scripts. Recipients must retain access to that source; a private Git URL alone is not a substitute for supplying it. Host Python/glibc/libstdc++ remain system dependencies and are not replaced or bundled. The earlier paragraphs describing the pre-distribution state are historical.
