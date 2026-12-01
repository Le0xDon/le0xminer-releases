# Le0xMiner для Ubuntu · первый запуск

Le0xMiner 1.0 Beta, сборка 2, майнит Discrete (XDS) на процессорах AMD и Intel x86-64 под Ubuntu 22.04 и 24.04. Начать проще с **POOL**. Для него достаточно публичного адреса XDS. Для **SOLO** понадобятся локальная нода Discrete и зашифрованный кошелёк.

## Скачать и проверить

Скачайте в пустую папку пять файлов одного выпуска. У архивов короткие подписи на странице релиза. Сохраните полные имена, которые предлагает браузер. Эти имена указаны в подписанном списке контрольных сумм.

| Файлы | Для чего нужны |
|---|---|
| [Le0xMiner-1.0-beta.2-linux-x64.tar.gz][binary] | Готовый майнер |
| [Le0xMiner-1.0-beta.2-open-components.tar.gz][source] | Соответствующие открытые исходники и сценарии сборки |
| [SHA256SUMS][sums] · [SHA256SUMS.sig][signature] · [Открытый ключ выпуска][key] | Проверка обоих архивов |

Сверьте отпечаток ключа Ed25519 через независимый доверенный канал. Откройте Bash в папке загрузки и выполните весь блок от обычного пользователя. Если проверка завершится ошибкой, выполнение остановится до распаковки.

```bash
(
  set -euo pipefail
  umask 077
  key=Le0xMiner-release-public-key.pub
  fingerprint=$(openssl pkey -pubin -in "$key" -outform DER | sha256sum | cut -d' ' -f1)
  test "$fingerprint" = a95a45fc182f4a6e45c34fbd755de60614f53af631ee169f17c107fd21438ab6
  openssl pkeyutl -verify -rawin -pubin -inkey "$key" -in SHA256SUMS -sigfile SHA256SUMS.sig
  sha256sum --strict -c SHA256SUMS

  archive=Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz
  prefix="$HOME/.local/opt/le0xminer"
  install -d -m 700 "$prefix"
  tar --keep-old-files -xzf "$archive" -C "$prefix"
  "$prefix/${archive%.tar.gz}/le0xminer" doctor
)
```

У обоих архивов должен появиться результат `OK`, а у `doctor` — `package_integrity.verified` со значением `true`. В каждом терминале для дальнейших команд откройте распакованный каталог.

```bash
cd "$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18"
```

**При обновлении** указывайте прежний `--state-dir` при запуске, просмотре статуса и остановке. Если вы уже использовали `~/.local/state/le0xminer/v02-pool` или собственный путь, сохраните его. Профиль и журнал комиссии останутся доступны. В примерах ниже путь `~/.local/state/le0xminer/pool` предназначен для новой установки.

## Первый запуск POOL

Вставьте в редакторе свой **полный публичный адрес Discrete mainnet** одной строкой, сохраните файл и закройте редактор. При первом запуске майнер выполнит QUICK, сохранит профиль и приступит к работе.

```bash
umask 077
install -d -m 700 "$HOME/.config/le0xminer"
editor "$HOME/.config/le0xminer/payout.address"
chmod 600 "$HOME/.config/le0xminer/payout.address"
./le0xminer pool --address-file "$HOME/.config/le0xminer/payout.address" \
  --state-dir "$HOME/.local/state/le0xminer/pool"
```

В другом терминале можно посмотреть результаты настройки, число завершённых PoW и принятых шар.

```bash
./le0xminer status --state-dir "$HOME/.local/state/le0xminer/pool"
```

Чтобы завершить сеанс, выполните команду ниже.

```bash
./le0xminer stop --state-dir "$HOME/.local/state/le0xminer/pool"
```

Соединение с MeshPool использует обычный TCP без TLS. Выбирайте доверенную сеть. Пул отдельно учитывает принятые шары, начисления PPLNS и фактические выплаты.

## Запуск SOLO

Подготовьте зашифрованный mining wallet Discrete **для mainnet** и отдельный файл с его паролем. Сохраните резервную копию кошелька в безопасном месте. Пример использует два уже существующих файла. Если они хранятся в другом месте, подставьте их фактические пути. Кошелёк читает локальная нода.

В первом терминале запустите ноду. При использовании существующей базы укажите прежний каталог данных и предварительно остановите другую ноду, которая его использует.

```bash
install -d -m 700 "$HOME/.config/le0xminer"
chmod 600 "$HOME/.config/le0xminer/solo.wallet" "$HOME/.config/le0xminer/solo.password"
./le0xminer node --mainnet --data-dir "$HOME/.local/share/le0xminer/node" \
  --wallet "$HOME/.config/le0xminer/solo.wallet" \
  --password-file "$HOME/.config/le0xminer/solo.password"
```

Оставьте ноду работающей. Когда она готова, запустите майнер во втором терминале, указав тот же каталог ноды. Перед первым подбором майнер дождётся синхронизации.

```bash
./le0xminer solo --data-dir "$HOME/.local/share/le0xminer/node" \
  --state-dir "$HOME/.local/state/le0xminer/solo"
```

В другом терминале проверьте состояние.

```bash
./le0xminer status --state-dir "$HOME/.local/state/le0xminer/solo"
```

Для остановки вычислений выполните команду ниже. Ноду можно оставить синхронизироваться. Чтобы завершить и её, после остановки майнера нажмите Ctrl-C в терминале ноды.

```bash
./le0xminer stop --state-dir "$HOME/.local/state/le0xminer/solo"
```

## Режимы настройки

| Режим | Примерная длительность | Параметры запуска `pool` или `solo` |
|---|---|---|
| **QUICK** | 3–5 минут | Используется по умолчанию |
| **FULL** | 10–15 минут | `--tune-mode full` |
| **EXPERT** | Может занять 2 часа и более | `--tune-mode expert` |
| **MANUAL** | Без подбора | Например, `--kernel reference --threads 4 --no-autotune` |

Майнер проверяет доступные ядра `reference`, `pair` и `indices`. Время зависит от CPU и выделенных ресурсов. Синхронизация ноды занимает отдельное время. Совместимый профиль используется после перезапуска, переподключения и комиссионной сессии. Чтобы заново подобрать настройки, остановите майнер и добавьте к команде запуска, например, `--retune --tune-mode full`.

## Комиссия и обновления

SOLO и POOL используют 2% активного вычислительного времени для DEVFEE. Обычный цикл включает примерно 49 минут USER и 60 секунд DEVFEE. Настройка, ожидание задания и синхронизация не увеличивают эти счётчики. USER и DEVFEE используют раздельные worker и статистику, даже когда адрес выплат совпадает. Полезный пользовательский H/s доступен в `average_user_hs_wall`, фактическая доля текущей политики — в `current_policy_actual_percent`.

Для обновления или отката остановите майнер и сохраните текущие каталог состояния, базу, журналы и профиль. Замена программы допускает продолжение работы с накопленным учётом. [Установка и пользовательские службы](INSTALL.md) · [Откат](ROLLBACK.md) · [Результаты измерений](PERFORMANCE.md)

[binary]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz
[source]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-1.0-beta.2-open-components-f18c26701b18-source.tar.gz
[sums]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/SHA256SUMS
[signature]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/SHA256SUMS.sig
[key]: https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2/Le0xMiner-release-public-key.pub
