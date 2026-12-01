# Third-party licenses and provenance

The [component license map](V02_BOUNDARY.md) describes the native application, the replaceable LGPL DiscretePower/PQ library and the separate GPL node. The open-components archive includes the matching sources, build scripts, patches and per-file notices. Earlier GPL grants remain in effect.

# Лицензии и происхождение

Оригинальные открытые дополнения Le0xMiner 0.1 распространяются под `GPL-3.0-or-later`. Исходный корневой `LICENSE` Discrete сохранён как `LICENSE` и `licenses/Discrete-LICENSE` без изменений; он содержит GPL v3. В заголовках выбранных consensus/PQ-файлов Discrete указана LGPL v3 or later. Оба текста сохранены (`GPL-3.0.txt`, `LGPL-3.0.txt`); исходные уведомления не удалялись. Корневая GPL и per-file LGPL/BSD/MIT условия учитываются вместе; уведомления и права сторонних авторов не переоформляются.

- Discrete/Karbo/CryptoNote/Bytecoin: copyright и условия находятся в каждом перенесённом файле; источник зафиксирован в `docs/PROVENANCE.md`.
- yespower/yescrypt и адаптация Karbo: BSD-подобные условия и уведомления Colin Percival/Alexander Peslyak/The Karbo developers сохранены в `third_party/discrete/crypto/yespower.{c,h}`. `sysendian.h` и остальные crypto-файлы сохраняют собственные условия.
- BLAKE: исходные файлы сохранены дословно, включая ссылку на reference code. Отсутствие header не использовалось как разрешение: reference автора Jean-Philippe Aumasson опубликован под CC0, текст сохранён в BLAKE-CC0.txt; BSD notice исходной линии Monero — Monero-BLAKE-notice.txt. Discrete/Karbo дополнения продолжают покрываться исходной GPL/LGPL и уведомлениями upstream. Проверка/ссылки — AUDIT_20261117.md.
- liboqs: MIT, `third_party/liboqs/LICENSE.txt`; дополнительные лицензии встроенных реализаций ML-DSA/ML-KEM сохранены в их подкаталогах. Discrete-патч детерминированного keygen описан в `third_party/liboqs/UPSTREAM.md`.
- Исторические `search.py`, тест поиска и PWX round helpers восстановлены из переданного пользователем архива; отдельной лицензии в этих файлах нет. Новые изменения в этом проекте распространяются под лицензией Le0xMiner; 2026-11-17 владелец проекта подтвердил авторство оригинальных Le0xMiner/Codex дополнений и разрешил GPL-3.0-or-later. Точные файлы/SHA256 — RESEARCH_CONTRIBUTIONS.json; исходные BSD/GPL/LGPL условия производных фрагментов сохраняются.
- GCC, CMake, Ninja, Python и Boost используются как внешние инструменты/зависимости воспроизведения; их бинарники в Git не включены. SHAKE/ML-DSA обеспечивает включённая liboqs. Для актуального native runtime используются системные libcrypto и SQLite.

Все лицензии liboqs сохранены вместе с исходниками; полный список точных импортов и SHA256 — `docs/IMPORT_MANIFEST.json`.

Полный SOLO runtime добавлен из того же Discrete commit в `third_party/discrete-node/`; оригинальный LICENSE и уведомления каждого файла сохранены. Его CryptoNote/Karbo/Discrete/miniupnpc/LMDB/gtest/ChaCha20-Poly1305 и прочие встроенные компоненты сохраняют свои исходные условия в том же дереве. Повторный liboqs заменён ссылкой на уже включённый неизменённый snapshot. Состав pinned файлов зафиксирован в `node/UPSTREAM_MANIFEST.json`.

POOL добавляет восемь verbatim файлов из того же upstream (PQ seed/KEM/address и Common JSON). Все исходные заголовки сохранены, SHA256 добавлены в IMPORT_MANIFEST.json. Открытые Stratum backend, glue и offline devfee model версии 0.1 — GPL-3.0-or-later; код закрытых совместимых майнеров не использован. Нет новых распространяемых бинарных зависимостей. Разрешение владельца для оригинальных research additions записано в RESEARCH_CONTRIBUTIONS.json; это не присвоение прав на сторонний код.

В версии 0.1 runtime orchestrator, durable ledger, ActiveClock/lease glue и соответствующие тесты распространяются под GPL-3.0-or-later. SQLite используется через стандартный Python sqlite3; новые third-party исходники/бинарники не добавлялись. Валидатор публичного address реализует формат, сверенный с уже включённым официальным PqAddress.cpp и native decoder. Публичный payout предоставлен владельцем для конфигурации; секретные wallet материалы не импортировались.

The release includes [collected third-party notices](THIRD_PARTY_NOTICES.txt) and the Boost/OpenSSL copyright records for statically linked dependencies. The source archive includes `docs/PROVENANCE.md`, `docs/IMPORT_MANIFEST.json` and `node/UPSTREAM_MANIFEST.json`. Python, glibc and libstdc++ are system dependencies.
