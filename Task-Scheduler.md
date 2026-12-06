# Task-Scheduler (Ilch 2 ≥ 2.2.21)

Der Task-Scheduler führt regelmäßig anfallende Wartungsaufgaben aus, **ohne Queue** und **ohne zwingend benötigten Cron-Job**: Normaler Seitenbesuch ist der Auslöser. Pro Besucheranfrage (Frontend, Admin-Center, AJAX- und CMS-Seiten) wird **höchstens eine** fällige Aufgabe gestartet. Ab **Ilch 2.2.23** steht zusätzlich ein optionaler, token-geschützter Cron-Endpunkt zur Verfügung (siehe [Cron-Endpunkt](#cron-endpunkt-ab-ilch-2223)), der fällige Aufgaben auch ohne Besucheranfragen abarbeitet.

## Funktionsprinzip

- Ein `Scheduler`-Objekt wird einmal pro Anfrage in `Page::loadCms()` erzeugt und im Registry unter dem Schlüssel `'scheduler'` abgelegt. `runDue()` wird dort **automatisch** aufgerufen – Module müssen es selbst nicht aufrufen.
- Es wird die **älteste fällige und freigegebene** Aufgabe ermittelt (Index `idx_due`).
- Die Aufgabe wird **atomar per Lease-Token** in Besitz genommen, sodass parallele Besucher dieselbe Aufgabe nie doppelt ausführen.
- Der Handler wird außerhalb einer Transaktion ausgeführt; das Ergebnis-Update greift nur, solange das eigene Lease-Token noch gültig ist.
- Alle Fehler – fehlende Tabelle bei einer frischen Installation, die Update-Anfrage selbst, die OpCache-Übergangsphase, Handler-Fehler – werden abgefangen. **Kein Fehler des Schedulers schlägt auf die aktuelle Seite durch.**

## Cron-Endpunkt (ab Ilch 2.2.23)

Ab **Ilch 2.2.23** wird der Task-Scheduler um einen optionalen, **token-geschützten Cron-Endpunkt** ergänzt. Er richtet sich an Seiten mit wenig oder keinem Traffic, bei denen fällige Aufgaben sonst lange auf den nächsten Seitenbesuch warten würden. Der normale Seitenbesuch bleibt der primäre Auslöser – der Endpunkt ist eine Ergänzung, kein Ersatz.

**Modul `cron`:** Der Endpunkt gehört zum neuen Systemmodul `cron` (nicht in der Modul-Auswahl gelistet). Das Modul wird mit der Version 2.2.23 ausgeliefert und verwaltet den Endpunkt-Token.

**Endpunkt-URL:**

```
index.php/cron/cron/check/token/<token>
```

Der Token ist die einzige Zugangsprüfung: Der Endpunkt ist ohne Session und ohne Login von einer einfachen Crontab aufrufbar. Ein fehlender oder falscher Token wird mit einem kahlen **404** beantwortet, der sich von jeder anderen unbekannten URL unterscheidet (kein „Oracle“). Der Endpunkt beendet die Anfrage sofort nach dem JSON-Output.

**Verhalten pro Aufruf:**

1. **Update-Prüfung** – gecacht und mit einer Stundengrenze zur Aktualität sowie einem nicht blockierenden File-Lock geschützt (läuft dadurch pro Stunde höchstens einmal).
2. **Fällige Scheduler-Aufgaben** – werden in einer Schleife abgearbeitet, begrenzt durch das Request-Budget des Schedulers (`timeLeftMs()`). Eine lange laufende Aufgabe kann das Budget daher um höchstens eine Aufgabe überschreiten.

Die JSON-Antwort enthält den Update-Status (`'fresh'`, `'ok'` oder `'failed'`) und die verstrichene Zeit in Millisekunden:

```json
{"update": "ok", "ms": 42}
```

**Token-Verwaltung:** Der Token wird beim Install bzw. beim Update auf 2.2.23 als `cron_check_token` in der Config-Tabelle erzeugt (64 hex-Zeichen). Er ist unter *Einstellungen → Cronjob* im Admin-Center einsehbar (als Reiter dort verlinkt) und kann dort regeneriert werden. Nach einer Regeneration muss die neue URL in der Crontab eingetragen werden.

Empfohlener Crontab-Eintrag (wird auf der Einstellungsseite angezeigt):

```
* * * * * curl -s -o /dev/null 'https://<domain>/index.php/cron/cron/check/token/<token>'
```

**Schutzmechanismen:** Alle Schutzmechanismen des Schedulers gelten für den Endpunkt unverändert (Budget, Lease, Retry/Backoff, Protokollierung). Auch hier gilt: **Handler müssen idempotent sein** – der Endpunkt kann dieselben Zeit-Slots ausführen wie Catch-up- oder Lease-Läufe.

## Schutzmechanismen

| Mechanismus | Verhalten |
|---|---|
| **Budget** | Eine Anfrage, die bereits 5000 ms (`BUDGET_MS`) für ihre eigene Arbeit gebraucht hat, startet keine neue Aufgabe. Handler, die viele Zeilen verarbeiten, sollen mit `timeLeftMs()` prüfen und früh abbrechen. |
| **Lease** | Eine übernommene Aufgabe ist 60 Sekunden (`LEASE_SECONDS`) gesperrt. Wird die Anfrage während der Ausführung abgebrochen, ist die Aufgabe nach 60 s wieder übernehmbar. |
| **Retry / Backoff** | Fehlgeschlagene Läufe werden mit exponentiellem Backoff wiederholt: `60 s · 2^(failures − 1)`, mit einer Obergrenze von 3600 s (`RETRY_MAX_SECONDS`). Ein erfolgreicher Lauf setzt den Fehlzähler zurück. |
| **Catch-up** | Die nächste Ausführung einer Intervall-Aufgabe wird aus der tatsächlichen Startzeit abgeleitet. Eine verspätete Aufgabe holt daher je einen Lauf pro Anfrage nach, bis sie wieder aktuell ist. |
| **Idempotenz** | Catch-up-Läufe und Lease-Ablauf nach einem Absturz können denselben Zeit-Slot **zweimal** ausführen. **Handler müssen idempotent sein.** |
| **Protokollierung** | Fehler landen im Admin-Center unter *Infos → Logs* (System-User-ID 1) sowie je Aufgabe in `last_error` (255 Zeichen). Scheitert das Schreiben in die Log-Tabelle, wird als Fallback `\error_log()` genutzt. |

## Aufgaben-Tabelle

Alle Aufgaben liegen in der Tabelle `[prefix]_scheduler_tasks`. Sie wird **vom Admin-Modul** beim Install bzw. beim Update auf 2.2.21 angelegt – Module müssen die Tabelle nicht selbst erstellen.

## Aufgaben anlegen

Aufgaben werden in der Modul-Config (`Modules\<Modul>\Config\Config`) angelegt. Zum idempotenten Anlegen wird `ensureTask()` verwendet (existiert die Aufgabe, wird deren ID zurückgegeben, sonst wird sie erstellt):

```php
// Modules\<Modul>\Config\Config
public function install()
{
    $this->queryMulti($this->getInstallSql());

    (new \Ilch\Scheduler\Scheduler($this->db()))->ensureTask([
        'name'             => 'comments.cleanup',
        'handler'          => 'comments.cleanup',
        'type'             => \Ilch\Scheduler\Scheduler::TYPE_DAILY,
        'daily_time'       => '03:00:00',      // H:i:s
        'timezone'         => 'Europe/Berlin', // IANA, optional (sonst Seitendefault)
        'payload'          => ['max_age_days' => 30],
    ]);
}
```

Verfügbare Schlüssel bei `ensureTask()`/`createTask()`:

| Schlüssel | Typ | Bedeutung |
|---|---|---|
| `name` | `string` | Eindeutiger Aufgabenname, 1–191 Zeichen aus `[A-Za-z0-9._-]` |
| `handler` | `string` | Registrierter Handler-Name (Konvention: `<modulkey>.<aufgabekey>`) |
| `type` | `string` | `'interval'` (Default) oder `'daily'` |
| `interval_seconds` | `int` | Bei `interval`-Aufgaben erforderlich, ≥ 1 |
| `daily_time` | `string` | Bei `daily`-Aufgaben erforderlich, Format `H:i:s` |
| `timezone` | `string\|null` | IANA-Zone für `daily`-Aufgaben; `null` = Seitendefault |
| `payload` | `array\|string\|null` | Wird als JSON gespeichert und dem Handler **dekodiert als `?array`** übergeben |
| `enabled` | `bool` | Default `true`; deaktivierte Aufgaben werden nie gestartet |

### Beispiel: Intervall-Aufgabe

```php
(new \Ilch\Scheduler\Scheduler($this->db()))->ensureTask([
    'name'             => 'newsletter.queue.process',
    'handler'          => 'newsletter.queue.process',
    'type'             => \Ilch\Scheduler\Scheduler::TYPE_INTERVAL,
    'interval_seconds' => 900, // alle 15 Minuten
    'payload'          => ['batch_size' => 25],
]);
```

### Systemmodule

Systemmodule (z. B. `admin`, gekennzeichnet durch `'system_module' => true` in der Config) können im Admin-Center **nicht deinstalliert werden** – ihr `uninstall()` wird daher nie aufgerufen. Deshalb **müssen** sie ihre Scheduler-Aufgaben **nicht** in `uninstall()` aufräumen. Es genügt, sie in `install()` (und bei Bedarf in `getUpdate()`) per `ensureTask()` anzulegen:

```php
public function install()
{
    $this->queryMulti($this->getInstallSql());
    $this->createScheduledTasks();
}

public function createScheduledTasks(): void
{
    $scheduler = new \Ilch\Scheduler\Scheduler($this->db());

    $scheduler->ensureTask([
        'name'       => 'admin.authTokens.cleanup',
        'handler'    => 'admin.authTokens.cleanup',
        'type'       => \Ilch\Scheduler\Scheduler::TYPE_DAILY,
        'daily_time' => '03:00:00',
    ]);
}
```

Falls ein Modul in einer **Update-Version** eine neue Aufgabe einführt, wird derselbe `ensureTask()`-Aufruf in den passenden `getUpdate()`-Fall der Modul-Config gestellt.

### Nicht-Systemmodule

Nicht-Systemmodule können deinstalliert werden und **müssen** ihre Aufgaben deshalb in `uninstall()` per `deleteTask()` entfernen. `deleteTask()` ist bewusst idempotent: Ein Aufruf ohne existierende Aufgabe (z. B. nach einem fehlgeschlagenen Install) ist harmlos und bricht `uninstall()` nie ab.

```php
public function install()
{
    $this->queryMulti($this->getInstallSql());

    (new \Ilch\Scheduler\Scheduler($this->db()))->ensureTask([
        'name'       => 'comments.cleanup',
        'handler'    => 'comments.cleanup',
        'type'       => \Ilch\Scheduler\Scheduler::TYPE_DAILY,
        'daily_time' => '03:00:00',
    ]);
}

public function uninstall()
{
    (new \Ilch\Scheduler\Scheduler($this->db()))->deleteTask('comments.cleanup');
}
```

> **Zusammenfassung:** Systemmodule → kein `deleteTask()` nötig (sie werden nie deinstalliert). Nicht-Systemmodule → `deleteTask()` in `uninstall()` **Pflicht**.

## Handler

Jedes Modul stellt seine Handler als **selbstregistrierende Dateien** im Ordner

```
application/modules/<modulkey>/scheduler/
```

bereit. Der Ordner wird **lazy** eingebunden – erst wenn tatsächlich eine Aufgabe des Moduls fällig ist. Jede PHP-Datei im Ordner registriert beim Einbinden ihre(n) Handler(s) selbst.

- Handler-Namen folgen der Konvention `<modulkey>.<aufgabekey>`; der Modulkey muss ein einfacher, kleingeschriebener Identifier sein.
- Die Handler-Methode erhält den dekodierten `payload` und das `Scheduler`-Objekt:

```php
<?php

namespace Modules\Comments\scheduler;

use Ilch\Scheduler\Scheduler;

final class Cleanup
{
    public static function handle(?array $payload, Scheduler $scheduler): void
    {
        $maxAgeDays = (int)($payload['max_age_days'] ?? 30);

        // … Arbeit in kleinen Schritten erledigen …
        if ($scheduler->timeLeftMs() < 100) {
            return; // Rest für den nächsten fälligen Lauf
        }
    }
}

// Selbstregistrierung: Diese Datei wird nur lazy-included,
// wenn eine 'comments.'-Aufgabe fällig ist.
Scheduler::registerHandler('comments.cleanup', [Cleanup::class, 'handle']);
```

`Scheduler::registerHandler()` ist statisch; die Registrierung unter demselben Namen überschreibt den vorherigen Handler. Core-Aufgaben (Präfix `core.`) sowie Plugin-Handler können direkt im Bootstrap registriert werden.

## Registry in der Handler-Laufzeit

Zum Zeitpunkt der Handler-Ausführung stehen im Registry **nur** folgende Services:

| Schlüssel | Verfügbarkeit im Handler |
|---|---|
| `'startTime'` | ✅ |
| `'db'` | ✅ (z. B. `Registry::get('db')`) |
| `'config'` | ✅ (`\Ilch\Config\Database`) |
| `'scheduler'` | ✅ |
| `'translator'` | ❌ **wird erst später in `loadPage()` registriert – darf im Handler NICHT verwendet werden!** |

## Budget im Handler verwalten

Handler, die große Datenmengen verarbeiten, sollen in kleinen Schritten arbeiten und mit `timeLeftMs()` prüfen, ob noch Restbudget vorhanden ist:

```php
while ($remaining = true) {
    if ($scheduler->timeLeftMs() < 100) {
        break; // Rest wird beim nächsten fälligen Lauf fortgesetzt
    }
    // … z. B. 25 Zeilen verarbeiten …
}
```

Überschreitet ein Handler das Budget trotzdem, wird der Lauf zu Ende geführt und die Überschreitung lediglich protokolliert.

## Aufgaben verwalten (API)

| Methode | Zweck |
|---|---|
| `ensureTask(array $data): int` | Idempotente Anlage (existiert → ID, sonst erstellen) |
| `createTask(array $data): int` | Anlage, wirft bei ungültigen Daten bzw. Name-Kollision eine `\InvalidArgumentException` |
| `updateTask(string $name, array $data): void` | Teil-Update nach Name; bei Änderung von `type`, `interval_seconds`, `daily_time` oder `timezone` wird `next_run` neu berechnet (auch explizites `NULL` für `timezone` möglich) |
| `deleteTask(string $name): void` | Idempotente Löschung nach Name |
| `getTask(string $name): ?Task` | Eine Aufgabe nach Name laden |
| `getAllTasks(): array` | Alle Aufgaben, nach Name sortiert |
| `timeLeftMs(): float` | Restbudget der aktuellen Anfrage in ms |
| `countDueTasks(): int` | Anzahl der aktuell fälligen Aufgaben (read-only, Fehler werden abgefangen). Ab 2.2.23; wird u. a. vom Cron-Endpunkt genutzt |

## Best Practices

- Handler **immer idempotent** schreiben (Catch-up und Lease-Ablauf können doppelte Ausführung desselben Slots verursachen).
- Große Jobs **in Batches** aufteilen und mit `timeLeftMs()` abbrechen.
- Im Handler **nicht** auf `'translator'` oder andere spätere Registry-Einträge bauen.
- Aufgabennamen nach der Konvention `<modulkey>.<aufgabekey>` vergeben.
- `ensureTask()` statt `createTask()` verwenden, damit Install/Update sicher wiederholbar sind.
- Nicht-Systemmodule: `deleteTask()` in `uninstall()` nicht vergessen; Systemmodule können darauf verzichten.
- Ab 2.2.23: Auf Seiten mit wenig Traffic den Cron-Endpunkt (Modul `cron`) über eine Crontab einrichten, damit fällige Aufgaben nicht auf den nächsten Seitenbesuch warten.