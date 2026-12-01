# Le0xMiner — первый запуск

**Ubuntu 22.04 / 24.04 · AMD и Intel x86-64 · 1.0 Beta, сборка 2**

[English guide](FIRST_RUN.md) · [Скачать](#скачать-и-проверить) · [POOL](#pool-с-публичным-адресом) · [SOLO](#solo-с-локальной-нодой) · [Если что-то не работает](#если-что-то-не-работает)

Один пакет поддерживает POOL и SOLO. Для POOL нужен ваш публичный адрес выплат XDS. Для SOLO дополнительно понадобятся локальная нода Discrete и зашифрованный mining wallet. В обоих режимах действует **комиссия разработчика 2% активного времени майнинга**.

**Обновляете установленный майнер?** Откройте [инструкцию по установке и обновлению](INSTALL.md). При запуске, просмотре статуса и остановке указывайте свой прежний каталог состояния. Примеры ниже используют `~/.local/state/le0xminer/pool` и `solo` для новых установок. Если раньше использовался `v02-pool` или собственный каталог, сохраняйте его имя.

## Перед запуском

Работайте от обычного пользователя. Самому майнеру `sudo` не нужен. На минимальной Ubuntu один раз установите необходимые пакеты:

```bash
sudo apt update
sudo apt install ca-certificates curl openssl python3 nano libsqlite3-0 libstdc++6
```

Нужен кошелёк или адрес выплат? Откройте [официальную инструкцию Discrete](https://github.com/discretecoin/discrete/blob/master/README.md#wallet-quickstart-simplewallet). В `simplewallet` выполните `address` и скопируйте **полный mainnet-адрес `disc1…`**, включая все символы в конце. POOL использует этот публичный адрес. Для SOLO дополнительно нужны зашифрованный файл mining wallet и отдельный файл с его паролем.

## Скачать и проверить

Выполните весь блок в **Bash**. Он скачает около 11 МБ из выпуска `v1.0-beta.2`, проверит ключ подписи и подписанные контрольные суммы, распакует майнер и запустит `doctor`. Майнинг при этом не запускается, исходники не компилируются.

Сверьте указанный отпечаток ключа со значением, полученным от автора по доверенному каналу. Сохраняйте исходные имена скачанных файлов: именно они указаны в списке контрольных сумм.

```bash
(
  set -euo pipefail
  umask 077
  release_url=https://github.com/Le0xDon/le0xminer-releases/releases/download/v1.0-beta.2
  binary=Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18.tar.gz
  source_archive=Le0xMiner-1.0-beta.2-open-components-f18c26701b18-source.tar.gz
  download_dir="$HOME/.cache/le0xminer/downloads/v1.0-beta.2"
  prefix="$HOME/.local/opt/le0xminer"
  install -d -m 700 "$download_dir" "$prefix"
  cd "$download_dir"

  for file in "$binary" "$source_archive" SHA256SUMS SHA256SUMS.sig Le0xMiner-release-public-key.pub; do
    curl --fail --location --show-error --retry 3 --proto '=https' --proto-redir '=https' \
      --output "$file" "$release_url/$file"
  done

  key=Le0xMiner-release-public-key.pub
  fingerprint=$(openssl pkey -pubin -in "$key" -outform DER | sha256sum | cut -d' ' -f1)
  test "$fingerprint" = a95a45fc182f4a6e45c34fbd755de60614f53af631ee169f17c107fd21438ab6
  openssl pkeyutl -verify -rawin -pubin -inkey "$key" -in SHA256SUMS -sigfile SHA256SUMS.sig
  sha256sum --strict -c SHA256SUMS

  pkg="$prefix/${binary%.tar.gz}"
  if [ ! -d "$pkg" ]; then
    tar --keep-old-files -xzf "$binary" -C "$prefix"
  fi
  "$pkg/le0xminer" doctor
)
```

Продолжайте после успешной проверки подписи: оба архива должны получить **OK**, а `doctor` — показать **`package_integrity.verified: true`**. Если эта версия уже распакована, блок проверит существующую копию через `doctor`, не перезаписывая её. При ошибке выполнение остановится; сначала найдите причину в [таблице ниже](#если-что-то-не-работает).

Предпочитаете скачивать через браузер? На [странице релиза](https://github.com/Le0xDon/le0xminer-releases/releases/tag/v1.0-beta.2) доступны те же пять файлов. Отдельный архив open-components содержит исходники и сценарии сборки; он включён в подписанный список контрольных сумм. Автоматические ссылки GitHub **Source code** содержат снимок репозитория распространения.

## POOL с публичным адресом

Выполните блок ниже. В `nano` вставьте свой полный публичный mainnet-адрес XDS **одной строкой**. Нажмите **Ctrl-O**, **Enter**, затем **Ctrl-X**. Вместо `nano` можно использовать привычный редактор.

```bash
(
  set -euo pipefail
  umask 077
  miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
  install -d -m 700 "$HOME/.config/le0xminer"
  nano "$HOME/.config/le0xminer/payout.address"
  test -s "$HOME/.config/le0xminer/payout.address"
  chmod 600 "$HOME/.config/le0xminer/payout.address"
  "$miner" pool --address-file "$HOME/.config/le0xminer/payout.address" \
    --state-dir "$HOME/.local/state/le0xminer/pool"
)
```

Оставьте терминал открытым. Настройка QUICK по умолчанию обычно занимает 3–5 минут, затем начинается майнинг с сохранённым профилем. Для постоянной работы в фоне воспользуйтесь [инструкцией по пользовательским службам](INSTALL.md).

Откройте второй терминал, чтобы посмотреть состояние:

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" status --state-dir "$HOME/.local/state/le0xminer/pool"
```

Во время настройки обычный пользовательский майнинг USER ещё не начался. После настройки счётчик завершённой работы USER должен расти. Отправленные и принятые шары появляются по мере нахождения подходящих результатов; время до первой принятой шары зависит от сложности и скорости. После штатного интервала DEVFEE майнер автоматически возвращается к USER.

Для остановки:

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" stop --state-dir "$HOME/.local/state/le0xminer/pool"
```

Для повторного запуска используйте ту же команду POOL и тот же каталог состояния. Снова редактировать файл адреса не требуется. Совместимый сохранённый профиль используется повторно.

MeshPool использует обычный TCP. Выбирайте доверенную сеть. Принятые шары, начисления PPLNS и выплаты в кошелёк — отдельные события.

## SOLO с локальной нодой

Используйте существующий зашифрованный **mining wallet Discrete для mainnet** или создайте его с помощью [официальных инструментов](https://github.com/discretecoin/discrete/blob/master/README.md#wallet-quickstart-simplewallet). Сохраните резервную копию в безопасном месте. Одного публичного адреса выплат для запуска SOLO недостаточно.

Пример предполагает, что у вас уже есть два файла:

- `~/.config/le0xminer/solo.wallet` — зашифрованный mining wallet;
- `~/.config/le0xminer/solo.password` — приватный текстовый файл с его паролем.

Если они хранятся в другом месте, подставьте фактические пути. Файлы читает локальная нода. Приведённые команды не создают и не импортируют кошелёк.

**Первый терминал — запуск ноды:**

```bash
(
  set -euo pipefail
  miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
  test -s "$HOME/.config/le0xminer/solo.wallet"
  test -s "$HOME/.config/le0xminer/solo.password"
  chmod 600 "$HOME/.config/le0xminer/solo.wallet" "$HOME/.config/le0xminer/solo.password"
  "$miner" node --mainnet --data-dir "$HOME/.local/share/le0xminer/node" \
    --wallet "$HOME/.config/le0xminer/solo.wallet" \
    --password-file "$HOME/.config/le0xminer/solo.password"
)
```

Для существующей базы блокчейна укажите её прежний каталог и остановите предыдущую ноду, которая его использует. С одной базой может работать только одна нода. Новая нода требует времени и места на диске для синхронизации перед майнингом.

**Второй терминал — запуск SOLO с тем же каталогом ноды:**

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" solo --data-dir "$HOME/.local/share/le0xminer/node" \
  --state-dir "$HOME/.local/state/le0xminer/solo"
```

Майнер дождётся синхронизации, при необходимости выполнит QUICK и начнёт работу USER. Посмотреть состояние можно в другом терминале:

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" status --state-dir "$HOME/.local/state/le0xminer/solo"
```

Рост завершённой работы USER подтверждает, что вычисления идут. Нахождение SOLO-блока зависит от вероятности: короткий сеанс без блока не означает, что майнер завис.

Для остановки:

```bash
miner="$HOME/.local/opt/le0xminer/Le0xMiner-1.0-beta.2-Discrete-Edition-Linux-x86_64-ubuntu22.04-f18c26701b18/le0xminer"
"$miner" stop --state-dir "$HOME/.local/state/le0xminer/solo"
```

Эта команда останавливает майнинг, а нода продолжает синхронизироваться. Чтобы завершить обе программы, сначала остановите майнер, затем нажмите **Ctrl-C** в терминале ноды. При следующем запуске используйте те же пути к кошельку, данным ноды и состоянию майнера.

## Настройка и профили

Добавляйте эти параметры к команде запуска `pool` или `solo`:

| Режим | Параметры | Обычное время настройки |
|---|---|---|
| QUICK | По умолчанию | 3–5 минут |
| FULL | `--tune-mode full` | 10–15 минут |
| EXPERT | `--tune-mode expert` | 2 часа и более |
| MANUAL | Например, `--kernel reference --threads 4 --no-autotune` | Без подбора |

Чтобы повторить подбор при наличии совместимого профиля, остановите майнинг и добавьте `--retune` вместе с выбранным режимом настройки. Иначе используется сохранённый профиль. Время зависит от CPU и доступных ресурсов; более долгий поиск не гарантирует более быстрый результат. Настройка, синхронизация блокчейна и обычный пользовательский майнинг — отдельные этапы.

## Комиссия разработчика

Оба режима используют **2% активного времени майнинга** для комиссии: номинально 49 минут USER и 60 активных секунд DEVFEE. Синхронизация, настройка и ожидание заданий не увеличивают активное время. Майнер автоматически возвращается к USER и сохраняет профиль.

USER и DEVFEE имеют отдельные worker и счётчики, даже если адрес выплат совпадает. Для сравнения полезного хешрейта делите завершённые USER PoW на полное прошедшее время штатных комиссионных циклов. [Полная политика комиссии](FEE_POLICY.md)

## Если что-то не работает

| Что вы видите | Что проверить |
|---|---|
| Нужная команда не найдена | Установите пакеты из начала инструкции. Блок скачивания выполняйте в Bash. |
| Не совпала подпись или контрольная сумма | Используйте файлы одного выпуска с исходными именами. Сверьте отпечаток ключа подписи. Не продолжайте после неудачной проверки. |
| Распакованная копия не проходит `doctor` | Сохраните текст ошибки и проверьте путь к пакету. Блок установки оставляет существующие файлы на месте и не исправляет изменённую копию. |
| SOLO находится в ожидании | Проверьте синхронизацию ноды, пиров, пути к кошельку и совпадение каталога данных ноды. |
| В POOL пока нет принятых шар | Проверьте полный адрес, соединение, текущее задание и счётчики отправленных/принятых шар. Рост завершённой работы и принятие шары — разные события. |
| QUICK запускается заново | Проверьте каталог состояния. Изменения бинарника, библиотеки, привязки к CPU или ограничений ресурсов могут сделать профиль несовместимым. |
| Большие страницы памяти недоступны | Обычные страницы тоже поддерживаются. Статус показывает фактический режим памяти работающего процесса. |
| SQLite сообщает об ошибке при перезапуске | Остановите runtime. Сохраняйте базу, WAL и журналы вместе. Следуйте [инструкции по восстановлению и откату](ROLLBACK.md). |

[Фоновая работа, обновление и прекращение использования](INSTALL.md) · [Сообщить о проблеме](https://github.com/Le0xDon/le0xminer-releases/issues/new/choose)
