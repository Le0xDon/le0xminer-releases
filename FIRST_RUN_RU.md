# Le0xMiner 1.0 Beta — Discrete Edition (build 2)

Для Ubuntu 22.04/24.04 x86-64. Из комплекта положите бинарный архив, архив открытых исходников, SHA256SUMS, SHA256SUMS.sig и Le0xMiner-release-public-key.pub в отдельный каталог. Отпечаток ключа сверьте по независимому доверенному каналу.

```bash
set -e
test "$(openssl pkey -pubin -in Le0xMiner-release-public-key.pub -outform DER | sha256sum | cut -d' ' -f1)" = a95a45fc182f4a6e45c34fbd755de60614f53af631ee169f17c107fd21438ab6
openssl pkeyutl -verify -rawin -pubin -inkey Le0xMiner-release-public-key.pub -in SHA256SUMS -sigfile SHA256SUMS.sig
sha256sum --strict -c SHA256SUMS
umask 077
mkdir -p "$HOME/.local/opt/le0xminer"
archive=(Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-*.tar.gz)
test "${#archive[@]}" -eq 1
tar -xzf "${archive[0]}" -C "$HOME/.local/opt/le0xminer"
cd "$HOME/.local/opt/le0xminer/${archive[0]%.tar.gz}"
./le0xminer doctor
```

**SOLO.** Для действующей установки используйте прежние каталоги ноды и состояния. Остановите прежний runtime и ноду до передачи базы. Существующий зашифрованный кошелёк и отдельный файл пароля должны быть доступны только вам. В первом терминале, из распакованного каталога:

```bash
./le0xminer node --mainnet --data-dir "$HOME/.local/share/le0xminer/node" \
  --wallet "$HOME/.config/le0xminer/solo.wallet" --password-file "$HOME/.config/le0xminer/solo.password"
```

Во втором терминале откройте тот же каталог. Когда нода готова, запустите runtime. Для контроля и остановки используйте те же пути:

```bash
./le0xminer solo --data-dir "$HOME/.local/share/le0xminer/node" --state-dir "$HOME/.local/state/le0xminer/solo"
# В другом терминале
./le0xminer status --state-dir "$HOME/.local/state/le0xminer/solo"
./le0xminer stop --state-dir "$HOME/.local/state/le0xminer/solo"
```

**POOL.** Сохраните полный публичный адрес XDS в payout.address. Контроллер сам запустит QUICK, если нет совместимого профиля. FULL и EXPERT доступны через `--tune-mode full` и `--tune-mode expert`.

```bash
umask 077
mkdir -p "$HOME/.config/le0xminer"
editor "$HOME/.config/le0xminer/payout.address"
./le0xminer pool --address-file "$HOME/.config/le0xminer/payout.address" --state-dir "$HOME/.local/state/le0xminer/pool"
# В другом терминале
./le0xminer status --state-dir "$HOME/.local/state/le0xminer/pool"
./le0xminer stop --state-dir "$HOME/.local/state/le0xminer/pool"
```

**Комиссия.** Оба режима передают 2% активного вычислительного времени DEVFEE. Обычный цикл содержит примерно 49 минут USER и 60 активных секунд DEVFEE. Индивидуальный случайный сдвиг до 30 с и превышение бюджета компенсируются последующим расписанием. В ожидании задания fee-пула доступная пользовательская работа продолжается. Совпадающий адрес поддерживается. Комиссионная сессия использует отдельный случайный идентификатор worker. Пул видит подключение по обычному TCP без TLS. Синхронизация и настройка не увеличивают U/F. Полезный H/s в статусе — `average_user_hs_wall`. Для доли именно текущей политики используйте `current_policy_actual_percent`. Предыдущая работа сохраняет ставку своего периода.

**Обновление и откат.** Остановите runtime, сохраните текущий профиль, оставьте базу и рабочий ledger на месте. Переключите каталог программы штатным установщиком из INSTALL.md. Для возврата выберите предыдущую версию по ROLLBACK.md. Восстанавливать старую копию рабочего ledger при обычном откате нельзя. Для удаления завершите runtime, затем ноду, отключите пользовательские службы и удалите каталог программы. Состояние, базу и кошелёк храните отдельно.
