# Отчёт по реверс-инжинирингу приложения **Muck** (REA)

- **Дата:** 2026-12-01
- **Объект:** `C:\Program Files (x86)\Steam\steamapps\common\Muck` (Steam appid 1625450)
- **Инструмент:** REA 7.0.0 (MCP), статический разбор Unity Mono-сборок + аудит раскрытия релиза
- **Режим:** только статический анализ. Код приложения не запускался, сетевые запросы не отправлялись, игра не запускалась. Все «уязвимости» ниже — **потенциальные**, требующие проверки на запущенном сервере.

---

## 1. Идентификация цели

| Параметр | Значение |
|---|---|
| Исполняемый файл | `Muck.exe` (636 752 байт) |
| Движок | Unity 2019.4.19f1, Mono (не IL2CPP) |
|Основная сборка игры | `Muck_Data/Managed/Assembly-CSharp.dll` |
| SHA-256 сборки | `5f9d0dc1e0e72f5493013c92d05ed9fb8628019f54f8bc02162dad0d2f20810c` |
| MVID | `8db17789-d6d5-48de-86ab-e696a5ff6b2b` |
| Размер сборки | 378 880 байт, PE32 / AnyCPU / IL-only |
| Метаданные | 434 типа, 2 694 поля, 2 566 методов, 1 099 MemberRef, 712 строк #US |
| Дерево каталога (directory digest) | `82ba92a2ea1af944658dfabb392035eb1d937d9d9ff2a13ad1c88813e3352253` |
| Вспомогательные сборки | `Facepunch.Steamworks.Win64.dll`, `Assembly-CSharp-firstpass.dll`, `UnityEngine.*`, `MonoBleedingEdge` |

Evidence: `ev_28a3e15cce315d07a55da66bf8081ffd2584c2f2983c61a8c0dd763e5c963375` (полиная метаданных сборки), `ev_d5744d150408d4452c15d81bb98b93b69d837b6b51e363f5c0d80a64b115d91a` (сводка), `ev_3a99412ce7fa574db45a5e8b2dddc8c4fa58f51f16297a5a7939ef18895e558b` (члены/IL), `ev_efc03289d65b9b7b6b6d1e08f751ba7b6643107a133f874abc6cab6324c92b73` (нативные границы: P/Invoke нет, 8 runtime-provided методов).

---

## 2. Краткое резюме

Найдено:

1. **Скрытые консольные команды в чате** — `/seed`, `/ping`, `/debug`, `/kill`, `/kick`. Не описаны в UI.
2. **Отладочный оверлей `/debug`** — показывает внутренние параметры сервера (HP/damage-множители, IP, Steam ID хоста, число мобов и т. д.).
3. **Сервер доверяет клиенту критические данные** — HP, позиция, урон по игрокам/мобам, выброс предметов. Статический IL показывает прямую запись в серверные поля без проверок диапазона/прав.
4. **Классический TCP/UDP-сервер без аутентификации** (прямое подключение по IP) наряду со Steam P2P-лобби.
5. **Отладочные/тестовые классы в релизной сборке** (`TestCenterDeleteThisLol`, `DebugNet`, `DebugObject`, `LaserTest`, `SpectateCameraTest` и др.).
6. **Раскрытие путей сборки и отладочных файлов** в релизе (уровень low–medium).

Итог аудита раскрытия релиза: `exposed=2` (medium=1, low=1), `unknown=10`, `not_assessed=3`. Evidence: `ev_da033a4e6d895a9ee6f207224cfe8a5977ba303676b4b89a9cf76db6e58064f1`.

---

## 3. Скрытые возможности

### 3.1. Команды чата (не видны в интерфейсе)

`ChatBox.SendMessage` проверяет первый символ строки: при `0x2F` (`/`) вызов переходит в `ChatBox.ChatCommand`. Внутри команда отделяется от аргумента по пробелу и сравнивается с literal-ами.

| Команда | Что делает (по IL) | Метод/токен |
|---|---|---|
| `/seed` | Берёт `GameManager.gameSettings.seed`, пишет его в буфер обмена и выводит в чат | `ChatBox.ChatCommand`, `0x060000c0`; `GameManager.get_gameSettings` |
| `/ping` | Отвечает `>pong` | там же |
| `/debug` | Вызывает `DebugNet.ToggleConsole()` — открывает/закрывает отладочный оверлей | `DebugNet.ToggleConsole`, `0x060006a9` |
| `/kill` | Вызывает `PlayerStatus.Damage(..., 0, 0, 1)` — самоубийство | `PlayerStatus.Damage`, `0x06000335` |
| `/kick <имя>` | Проверяет доступ и вызывает kick-метод; при неудаче пишет `Failed to kick player...` | `ChatBox.ChatCommand`, `0x060000c0` |

Evidence для команд: `ev_da73677f000dd7dc63cda1c0dfe13553ee3df0fe5f2a84813b208fd091eaa286`.

Дополнительно: `ChatBox.Awake` загружает `profanityList` (TextAsset) и локально фильтрует сообщения, заменяя совпадения на `muck` через `Regex.Replace`. Фильтр **клиентский**; на сервере во входящем `sendChatMessage` такая проверка не обнаружена.

### 3.2. Отладочный оверлей `DebugNet.Fps`

Метод `DebugNet.Fps` (`0x060006ab`, ~1212 байт IL) формирует оверлей со следующими строками (literal-ы #US):

- `ms / fps`, `m/s`, `ping`, up/down bytes и packets в секунду;
- `gos active/total`, `server ip`, `resources hashmap size`, `active mobs`;
- **`hp multiplier`, `damage multiplier`**;
- `Server host`, `My server id`, **`Am server owner`**;
- `Amount of mob zones`, `Only rock`, `Damage taken by any players`, `Any powerups picked up`.

Это внутренняя информация сервера/хоста, доступная через скрытую команду.

### 3.3. Тестовые и отладочные классы в релизе

В `Assembly-CSharp.dll` присутствуют типы: `DebugObject`, `DebugOnlinePlayers`, `DebugNet`, `ConsoleToGUI` (namespace `DebugStuff`), `LaserTest`, `NavmeshTest`, `SpectateCameraTest`, `TestAchievements`, `TestGlobalStats`, `TestGraphicsToggle`, `TestMoveText`, `TestPlayerAnimations`, `TestRagdoll`, `TestRotate`, `TestScroll`, `TestShieldHp`, `TestSpawnTrees`, **`TestCenterDeleteThisLol`**, `Commands`, `KeyListener`, `OnlyActivateForHost`, `NonSteamLobby`.

Скрытые режимы/настройки: `SpectatorCamera` / `StartSpectating`, `LobbySettings` (difficulty, friendlyFire, gamemode, seed), `NonSteamLobby` (игра без Steam по прямому IP), `LobbyVisuals.CopyLobbyId`, `DebugNet` bandwidth-счётчики. В строках также есть промо-ссылка `https://store.steampowered.com/app/1228610/KARLSON/` (`0x70000d99`).

---

## 4. Потенциальные уязвимости

> Статус «static candidate»: проверены метаданные и IL-инструкции обработчиков; **рантайм-тесты не проводились**. Оценка тяжести — предварительная.

### 4.1. HIGH — клиент управляет собственным HP (client-authoritative health)

**Evidence:** `ServerHandle.PlayerHp` (IL):

```
0: Packet.ReadInt  -> local0        // значение HP от клиента
1: Packet.ReadInt  -> local1
35: Client.player.currentHp = local0
57: local0 / local1 -> local2       // ratio
63: ServerSend.PlayerHp(local2)
```

Поле назначения оптимизировано по токену `0x0400059a` = **`Player.currentHp`**. Проверок диапазона, сравнения с максимальным HP или источником урона в обработчике нет. `ClientPackets.playerHp = 0x1a (26)`.

**Возможное влияние:** клиент может объявить произвольно высокое/низкое значение HP; сервер сохраняет его и рассылает другим игрокам → потенциальный «god mode» или мгновенная смерть. Требуется проверка, использует ли сервер это поле позже как единственный источник истины.

### 4.2. HIGH — клиент управляет позицией (teleport / speed hack)

**Evidence:** `ServerHandle.PlayerPosition`:

```
19: Packet.ReadVector3 -> local0
43: Client.player.pos = local0
65: ServerSend.PlayerPosition(id, local0, ...)
```

`0x0400058e` = **`Player.pos`**, `ClientPackets.playerPosition = 0x03 (3)`. Проверки дистанции/скорости/коллизий в обработчике не обнаружено; сервер просто ретранслирует координаты.

**Влияние:** мгновенная телепортация, обход карты/стен, подмена позиции для других игроков.

### 4.3. HIGH — клиент задаёт урон по игрокам

**Evidence:** `ServerHandle.PlayerHit` (504 байт IL): читает `ReadInt` (урон), `ReadInt` (цель), `ReadFloat`, `ReadInt`, `ReadVector3`. Есть проверки `GameSettings.friendlyFire` (`GameSettings.get_friendlyFire`) и существования цели, но итоговый урон считается через **`GameManager.CalculateDamage`** (`0x060005a8`) с участием принятого от клиента значения, затем **`Player.Damage`** (`0x0600062d`) и `ServerSend.HitPlayer` (`0x06000680`). `ClientPackets.playerHit = 0x14 (20)`.

**Влияние:** потенциальная подмена урона, урон по себе/другим игрокам в обход обычных правил. Частично ограничен friendly-fire-проверкой, но самом урон клиентский.

### 4.4. HIGH — клиент задаёт урон по мобам/боссам и получает kill-статистику

**Evidence:** `ServerHandle.PlayerDamageMob` (702 байт IL): читает id моба и `ReadInt` урона; проверяет `mobsInScene.ContainsKey(id)` и `hp > 0`, затем вычитает клиентское значение из HP моба (`0x060003ec`), вызывает `ServerSend.PlayerHitMob`, `LootExtra.DropMobLoot` / `LootExtra.BossLoot` и инкрементирует `Player.stats["Kills"]`. `ClientPackets.playerDamageMob = 0x15 (21)`.

**Влияние:** потенциальный one-shot боссов, фарм лута/киллов/достижений без реального боя.

### 4.5. MEDIUM — произвольный выброс предметов / дупликация

**Evidence:** `ServerHandle.ItemDropped`: читает два `Packet.ReadInt`, вызывает `ItemManager.GetNextId()` (`0x06000245`) и `ItemManager.DropItem(...)` (`0x06000246`), затем `ServerSend.DropItem` (`0x06000672`). `ClientPackets.dropItem = 0x0a (10)`, `dropItemAtPosition = 0x0b (11)`.

Инвентарь клиента на сервере не проверяется в этом обработчике → потенциальная генерация любого item id/количества и дупликация.

### 4.6. MEDIUM — подмена имени/чата, RichText-инъекция, спам

**Evidence:** `ServerHandle.WelcomeReceived` читает имя игрока из пакета (`Packet.ReadString`) и сохраняет его в `Player.username`; `ServerHandle.ReceiveChatMessage` (`0x0600065d`) читает строку и вызывает `ServerSend.SendChatMessage(id, username, message)` (`0x06000694`). `ClientPackets.welcomeReceived=1`, `sendChatMessage=0x17 (23)`.

Клиентский чат рендерится через TextMeshPro и сам конструирует теги `<color=...>` (см. `ChatBox.AppendMessage`). Фильтр нецензурных слов применяется только на отправляющем клиенте.

**Влияние:** подмена отображаемого имени, вставка тегов форматирования, спам без серверного rate-limit (последнее не проверялось на рантайме).

### 4.7. MEDIUM — сервер без аутентификации в прямом (не-Steam) режиме

**Evidence:** типы `Server`, `ServerHandle`, `Client`, `ThreadManagerServer`, `NetworkManager`, `NonSteamLobby`, `ServerConfig`; literal-ы:

```
"Starting server.. ver.0.7", "TclpListener on IP: {0}.", "Server started on port:",
"Incoming connection from {0}...", "{0} failed to connect: Server full!",
"hosting server on: ", "connecting to ip:", "connection has successfully been established..."
```

`Server.TCPConnectCallback` выдаёт id через `Server.GetNextId`; `ServerHandle.JoinRequest` проверяет только `Client.isJoined` («Player already joined: »), `WelcomeReceived` не требует токена/пароля. UDP-путь проверяет endpoint через `UDP.Connect` (`0x060009da`) и `UDP.HandleData` (`0x060009dc`), но это сетевой, не криптографический контроль. `Packet` — обычный Read/Write без подписи/шифрования.

**Влияние:** любой, кто знает IP:port, может подключиться; трафик поддаётся перехвату/модификации. Для Steam-пути есть проверка отправителя в `SteamPacketManager.HandlePacket`: `Received packet from someone other than server: ... Denying packet...`, но они относится к P2P-пакетам клиента, не к классическому TCP/UDP.

### 4.8. LOW — kicked-флаг и room-логика_only-for-host задаются клиентской кнопкой

`OnlyActivateForHost.OnEnable` отключает объект, если не хост; `OnlyActivateForHost.Kick` шлёт packet id 6 (`ServerPackets.playerKick`). `ChatBox.ChatCommand` для `/kick` выполняет проверку только в клиентском коде перед вызовом kick-метода. Полноценная серверная авторизация этой команды в статическом анализе не установлена.

---

## 5. Аудит раскрытия релиза (REA `audit_release_exposure`)

| Проверка | Статус | Severity | Наблюдение |
|---|---|---|---|
| `native.debug_companions` | exposed | **medium** | 3 файла `settings.map` в `MonoBleedingEdge/etc/mono/{2.0,4.0,4.5}` |
| `native.pdb_path` | exposed | low | CodeView-пути в 4 PE: `...\MonoPosixHelper.pdb`, `...\WindowsPlayer_Master_mono_x64.pdb`, `C:\Unity\Projects\car_new\arduinoTest\survival haha brrr\Temp\Assembly-CSharp-firstpass.pdb` |
| `text.credential_markers` | unknown | — | просканировано 19 текстовых членов, 2 пропущено; явных маркеров не найдено |
| `javascript.*`, `electron.*`, `go.*`, `rust.*` | unknown / not_assessed | — | не применимо к Unity Mono, либо косвенно (4 PE-образа проверены) |
| `native.hardening`, `macho.hardened_runtime`, `android.manifest` | not_assessed | — | требует отдельных инструментов |

Evidence: `ev_da033a4e6d895a9ee6f207224cfe8a5977ba303676b4b89a9cf76db6e58064f1`.

---

## 6. Границы доказательств и неизвестное

- REA **не загружал** сборку в CLR, **не декомпилировал C# в исходник** и **не запускал игру**: выводы основаны на метаданных PE/CLI и декодированных CIL-инструкциях (anchors), а также на литералах `#US` и Constants.
- Токены (`0x0400059a`, `0x060005a8` и др.) — build-local координаты, значимые только с указанным SHA-256/MVID. Разрешение токенов выполнено через ту же RET-сессию.
- Полевые значения, поведение Unity-объектов, реальные проверки на сервере (например, проверяется ли дистанция/урон в вызываемых методах `GameManager.CalculateDamage`, `Player.Damage`) **не исследовались до конца** — перечислены как «требует проверки».
- Сетевые атаки не воспроизводились. Серверная часть может дополнительно проверять данные в вызываемых методах; в самих обработчиках пакетов таких проверок нет.
- `identity`/`skills` не изменялись; P/Invoke-объявлений в `Assembly-CSharp.dll` нет (8 runtime-provided delegate-методов), нативные библиотеки через Steamworks идут через `Facepunch.Steamworks.Win64.dll`.
- Проверка `native.hardening` не выполнялась; Электрон/JS-проверки нерелевантны.

---

## 7. Рекомендации

1. Для хоста: не использовать классический режим по прямому IP в недоверенной сети; если нужен — добавить аутентификацию и TLS/DTLS.
2. Перенести расчёт HP/позиции/урона/инвентаря на сервер: клиент должен слать **намерения** (движение, атака, запрос крафта), а не финальные значения.
3. Добавить серверные проверки: диапазон HP, скорость/дистанция телепорта, дистанция/линия видимости атаки, максимальный урон, наличие предмета в инвентаре перед `DropItem`, rate-limit чата, санитизация RichText.
4. Удалить из релиза тестовые классы и `DebugNet`/`ConsoleToGUI`/`settings.map`; убрать CodeView PDB-пути при сборке.
5. Проверить на рантайме каждый пункт раздела 4 с запущенным локальным сервером (без воздействия на чужие игры) и подтвердить/опровергнуть гипотезы.

---

## Приложение A — ID Evidence REA и артефакты

| Описание | Evidence ID |
|---|---|
| Метаданные `Assembly-CSharp.dll` (полный) | `ev_28a3e15cce315d07a55da66bf8081ffd2584c2f2983c61a8c0dd763e5c963375` |
| Сводка сборки | `ev_d5744d150408d4452c15d81bb98b93b69d837b6b51e363f5c0d80a64b115d91a` |
| Члены/IL (сводка) | `ev_e5cb6ca915b8c20325900eced444b1dd686872073c9579e4d8f3b6fb3dac56e0` |
| Члены/IL (полный) | `ev_3a99412ce7fa574db45a5e8b2dddc8c4fa58f51f16297a5a7939ef18895e558b` |
| Нативные границы | `ev_efc03289d65b9b7b6b6d1e08f751ba7b6643107a133f874abc6cab6324c92b73` |
| Аудит раскрытия релиза | `ev_da033a4e6d895a9ee6f207224cfe8a5977ba303676b4b89a9cf76db6e58064f1` |
| Чаты/команды/debug (детально) | `ev_da73677f000dd7dc63cda1c0dfe13553ee3df0fe5f2a84813b208fd091eaa286` |
| Сервер/пакеты/игроки (детально) | `ev_5ddf13ec1c8ecef336304ad3d9b0c9e53ab2bc386407498a64deffc42b94eeaf` |
| Экспорт связки Evidence | `/tmp/muck-rea-evidence.json` |

Ключевые токены: `ChatBox.ChatCommand = 0x060000c0`, `DebugNet.Fps = 0x060006ab`, `DebugNet.ToggleConsole = 0x060006a9`, `ServerHandle.WelcomeReceived = 0x0600063d`, `ServerHandle.PlayerHp = 0x06000645`, `ServerHandle.PlayerPosition = 0x06000648`, `ServerHandle.ItemDropped = 0x0600064a`, `ServerHandle.PlayerHit = 0x06000656`, `ServerHandle.PlayerDamageMob = 0x0600065c`, `ServerHandle.ReceiveChatMessage = 0x0600065d`, `SteamPacketManager.HandlePacket`, `Server.TCPConnectCallback`, `Server.UDPReceiveCallback`.

---

*Отчёт подготовлен с помощью REA. Все утверждения разделены на наблюдения (Evidence), выводы (inferred) и неизвестное; отсутствие проверки не трактуется как отсутствие уязвимости.*
