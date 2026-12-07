## Database QueryBuilder
<details closed>
<hr>
<summary><u>Inhaltsverzeichnis</u></summary>
<ul>
  <li><a href="#database-querybuilder">Database QueryBuilder</a>
    <ul>
      <li><a href="#gemeinsame-grundlagen-where-bedingungen-und-bausteine">Gemeinsame Grundlagen: where-Bedingungen und Bausteine</a></li>
      <li><a href="#transaktionen">Transaktionen</a></li>
      <li><a href="#insert">Insert</a>
        <ul>
          <li><a href="#insert-ignore-und-replace">INSERT IGNORE und REPLACE</a></li>
          <li><a href="#einfügen-oder-aktualisieren-on-duplicate-key-update">Einfügen oder Aktualisieren (ON DUPLICATE KEY UPDATE)</a></li>
          <li><a href="#expression-werte-rohes-sql">Expression-Werte (rohes SQL)</a></li>
          <li><a href="#einfügen-aus-select-fromselect">Einfügen aus SELECT (fromSelect)</a></li>
        </ul>
      </li>
      <li><a href="#delete">Delete</a>
        <ul>
          <li><a href="#mehrtabellen-delete-joins-und-limit">Mehrtabellen-DELETE (Joins) und LIMIT</a></li>
        </ul>
      </li>
      <li><a href="#update">Update</a>
        <ul>
          <li><a href="#expression-werte-rohes-sql-1">Expression-Werte (rohes SQL)</a></li>
          <li><a href="#mehrtabellen-update-joins">Mehrtabellen-UPDATE (Joins)</a></li>
          <li><a href="#sortierung-limit-und-update-ignore">Sortierung, Limit und UPDATE IGNORE</a></li>
        </ul>
      </li>
      <li><a href="#select-und-result">Select und Result</a>
        <ul>
          <li><a href="#result">Result</a></li>
          <li><a href="#funktionen">Funktionen</a></li>
          <li><a href="#verwendung-von-aliasen">Verwendung von Aliasen</a></li>
          <li><a href="#distinct">DISTINCT</a></li>
          <li><a href="#kompliziertere-bedingungen---1-andere-operatoren-als-">Kompliziertere Bedingungen - 1. andere Operatoren als =</a></li>
          <li><a href="#kompliziertere-bedingungen---oder-bedingung">Kompliziertere Bedingungen - Oder Bedingung</a></li>
          <li><a href="#kompliziertere-bedingungen---verschachtelte-bedingung-mit-and-und-or">Kompliziertere Bedingungen - Verschachtelte Bedingung mit AND und OR</a></li>
          <li><a href="#kompliziertere-bedingungen---intervalle-between--not-between">Kompliziertere Bedingungen - Intervalle (BETWEEN / NOT BETWEEN)</a></li>
          <li><a href="#kompliziertere-bedingungen---reguläre-ausdrücke-regexp--not-regexp">Kompliziertere Bedingungen - Reguläre Ausdrücke (REGEXP / NOT REGEXP)</a></li>
          <li><a href="#kompliziertere-bedingungen---unterabfragen-in-exists-not-exists">Kompliziertere Bedingungen - Unterabfragen (IN, EXISTS, NOT EXISTS)</a></li>
          <li><a href="#sortierung">Sortierung</a></li>
          <li><a href="#verwendung-von-limit-ggf-mit-offset-und-page">Verwendung von Limit (ggf. mit offset und page)</a></li>
          <li><a href="#gruppierung-group-by">Gruppierung (GROUP BY)</a></li>
          <li><a href="#having">HAVING</a></li>
          <li><a href="#union">UNION</a></li>
          <li><a href="#zeilsperren-for-update--lock-in-share-mode">Zeilsperren (FOR UPDATE / LOCK IN SHARE MODE)</a></li>
          <li><a href="#abgeleitete-tabellen-select-als-from--oder-join-quelle">Abgeleitete Tabellen (SELECT als FROM- oder JOIN-Quelle)</a></li>
          <li><a href="#joins">Joins</a></li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
<hr>
</details>

Der QueryBuilder sollte direkt vom Mysql erstellt werden (also $this->db() in einem Mapper z.B.). Es gibt 4 verschiedene QueryBuilder für die verschiedenen Arten von Queries:

- Select

- Insert

- Update

- Delete

Der Ablauf ist stets gleich: Der QueryBuilder wird über eine der Methoden der `Mysql`-Klasse erzeugt, mit Methoden konfiguriert (Tabelle, Felder, Bedingungen usw.) und schließlich mit `execute()` ausgeführt. `Select` liefert dabei ein `Result`-Objekt zurück. `Insert`, `Update` und `Delete` geben die Anzahl der betroffenen Zeilen als `int` zurück; beim Einzel-Insert wird stattdessen der neue Primärschlüssel zurückgegeben.

Die QueryBuilder sollen sowohl intuitiv als auch einfach zu benutzen sein. Deshalb können Abfragen auf unterschiedliche Weise erstellt werden.

Für die folgenden Codebeispiele wird angenommen, dass man sich in einem Mapper befindet und `$this->db()` ein `\Ilch\Database\Mysql`-Objekt ist. Für jeden QueryBuilder gibt es eine Kurzform sowie die Möglichkeit, die Langform zu verwenden. Die Methoden `where` (einschließlich `orWhere` und `andWhere`) und `execute` stehen bei jedem QueryBuilder zur Verfügung. Bei `Insert` wird `where` jedoch ignoriert; es wird keine `WHERE`-Klausel ausgegeben.

Die in den Beispielen verwendeten Tabellen müssen nicht existieren, sondern dienen lediglich der Veranschaulichung.

Zur Vereinfachung werden die Klassennamen auf dieser Seite abgekürzt. Es ist daher von `Delete`, `Insert`, `Select`, `Update` und `Mysql` die Rede, obwohl sich diese Klassen im Namespace `Ilch\Database\Mysql` befinden.

### Methoden der `Mysql`-Klasse zum Erzeugen von QueryBuildern

- **insert**(string $into = null, array $values = null): Insert
- **delete**(string $from = null, array $where = null): Delete
- **update**(string|array $table = null, array $values = null, array $where = null): Update
- **select**(string|array $fields = null, string $table = null, array $where = null, array $orderBy = null, int|array $limit = null): Select

Hinweis: Die Kurzform von `select()` akzeptiert für die Tabelle nur einen String. Ein Tabellen-Array (z. B. `['u' => 'User']`) führt seit v2.2.0 zu einem `TypeError`. Vor v2.2.0 war dies zwar möglich, aber nie dokumentiert. Tabellen-Aliase (z. B. `from(['u' => 'User'])`) und abgeleitete Tabellen müssen daher immer in der Langform angegeben werden.

### Gemeinsame Grundlagen: `where`-Bedingungen und Bausteine

Alle vier QueryBuilder-Klassen erben von der gemeinsamen Basisklasse `QueryBuilder`. Daher stehen die Methoden `where()`, `andWhere()` und `orWhere()` sowie die Bausteine `comp()`, `andX()`, `orX()` und `expr()` bei jedem QueryBuilder zur Verfügung. Die `where`-Bedingung wird von `Select`, `Update` und `Delete` in der erzeugten Query verwendet. Bei `Insert` kann sie zwar gesetzt werden, wird aber nicht in der Query ausgegeben. `having()` ist nur bei `Select` wirksam; bei `Update` und `Delete` wird eine Exception ausgelöst.

**Die `where`-Syntax: `Feld [Operator] => Wert`**

Jeder Eintrag des `where`-Arrays hat die Form `Schlüssel => Wert`:

- **Nur der Feldname als Schlüssel** (z. B. `'name'`): Vergleich mit `=`.
- **Feld plus Operator als Schlüssel** (z. B. `'age >='`): Das Feld steht vor dem ersten Leerzeichen, der Operator danach. Auch Operatoren mit Leerzeichen funktionieren: `NOT LIKE`, `IS NOT`, `NOT BETWEEN` und `NOT REGEXP`.
- **Skalarer Wert:** wird maskiert (escaped) und in Anführungszeichen gesetzt.
- **Array-Wert:** ergibt eine `IN`-Liste (bei `=`) beziehungsweise `NOT IN` (bei `!=` oder `<>`). Bei `BETWEEN` beziehungsweise `NOT BETWEEN` muss das Array genau zwei Skalare enthalten.
- **`Select`-Objekt als Wert:** wird als Unterabfrage `(SELECT ...)` auf der rechten Seite ausgegeben. Erlaubte Operatoren sind `=`, `<>`, `!=`, `<`, `>`, `<=`, `>=`, `IN` und `NOT IN`. Bei `EXISTS` beziehungsweise `NOT EXISTS` wird keine linke Seite ausgegeben.
- **Ganzzahliger Schlüssel:** Der Wert muss dann ein String der Form `links operator rechts` sein, mit dem zwei Felder miteinander verglichen werden (typischerweise bei Join-Bedingungen). Beide Seiten werden als Bezeichner maskiert; Funktionsaufrufe (erkennbar an der Klammer) bleiben unverändert.

```php
$conditions = [
    'name' => 'Hans',           // `name` = "Hans"
    'age >=' => 18,             // `age` >= "18"
    'id IN' => [1, 2, 3],        // `id` IN ("1", "2", "3")
    'level =' => $sub,          // `level` = (SELECT ...)
    'EXISTS' => $sub,           // EXISTS (SELECT ...)
    'a.level = b.level',        // `a`.`level` = `b`.`level` (ganzzahliger Schlüssel)
];
```

**Die Bausteine: `comp()`, `andX()`, `orX()` und `expr()`**

- **`comp($fieldAndOperator, $value)`:** Erzeugt eine einzelne Vergleichsbedingung (Comparison). Der erste Parameter ist das Feld, optional gefolgt vom Operator. Der Wert ist ein Skalar, ein Array (für eine `IN`-Liste oder `BETWEEN`) oder ein `Select`-Objekt (für eine Unterabfrage).
- **`andX($conditions)`** beziehungsweise **`orX($conditions)`:** Erzeugt eine Gruppe von Bedingungen, die mit `AND` beziehungsweise `OR` verknüpft werden. Die Einträge dürfen alle Formen haben, die auch in einem `where`-Array erlaubt sind (Schlüssel-Wert-Paare oder Bausteine).
- **`expr($content)`:** Erzeugt einen Expression-Wert, der als rohes SQL übernommen wird, also nicht maskiert wird. Er eignet sich für MySQL-Funktionen und Ausdrücke wie `NOW()`, `counter + 1` oder `COUNT(*) > 1`.

Die Bausteine können in `where()`-Arrays, in `andX()`- und `orX()`-Gruppen sowie — bei `Select` — in `having()`-Arrays verwendet werden. Gruppen lassen sich mit `andX()` und `orX()` verschachteln. Ein `where`-Array darf dagegen keine verschachtelten normalen Arrays enthalten:

```php
$select = $this->db()->select();
$select->from(['u' => 'User']);

// Einzelne Bedingung als Baustein
$comp = $select->comp('u.age >', 18);

// Verschachtelte Gruppe: (level > 5 OR points >= 100)
$group = $select->orX([
    $select->comp('u.level >', 5),
    'u.points >=' => 100,
]);

// Beide kombinieren
$select->where([$comp, $group]);
```

Dieses Beispiel entspricht der folgenden Query:

```sql
SELECT * FROM `[prefix]_User` AS `u` WHERE (`u`.`age` > "18" AND (`u`.`level` > "5" OR `u`.`points` >= "100"));
```

**`andWhere()` und `orWhere()`: Bedingungen nachträglich hinzufügen**

`where()` ersetzt immer die bestehende `where`-Bedingung. `andWhere()` und `orWhere()` fügen Bedingungen hinzu. Wie genau sie sich auswirken, hängt davon ab, in welcher Form die bestehende `where`-Bedingung gesetzt wurde:

- Besteht die `where`-Bedingung bereits aus einer Gruppe (also einem Array oder einem Aufruf von `andX()` beziehungsweise `orX()`):
  - **Gleicher Verknüpfungsoperator:** Die neuen Bedingungen werden flach in die Gruppe aufgenommen.
  - **Gegensätzlicher Verknüpfungsoperator:** Die bestehende Gruppe wird als Teilgruppe in die neue Bedingung aufgenommen.
- **Achtung:** Ist die bestehende `where`-Bedingung ein einzelner Baustein (z. B. `where($select->comp(...))`), wird sie durch `andWhere()` beziehungsweise `orWhere()` nicht ergänzt, sondern ersetzt. Wer `andWhere()` oder `orWhere()` verwenden möchte, sollte die Bedingung daher zunächst als Array setzen (z. B. `where([$select->comp(...)])`).

```php
// Ausgangszustand: Array, also eine AND-Gruppe
$select->where(['u.age >' => 18]);

// Gleicher Operator: Die Bedingung wird flach in die AND-Gruppe aufgenommen
$select->andWhere(['u.level >' => 5]);
// -> WHERE (`u`.`age` > "18" AND `u`.`level` > "5")

// Gegensätzlicher Operator: Die bestehende Gruppe wird als Teilgruppe aufgenommen
$select->where(['u.age >' => 18, 'u.level >' => 5]);
$select->orWhere(['u.points >' => 100]);
// -> WHERE ((`u`.`age` > "18" AND `u`.`level` > "5") OR `u`.`points` > "100")
```

### Transaktionen

Mehrere Queries können atomar innerhalb einer Transaktion ausgeführt werden. Die Transaktionsmethoden stehen direkt auf dem `Mysql`-Adapter.

Methoden:

- **`beginTransaction()`**: `Mysql` – startet eine Transaktion. Innerhalb einer bestehenden Transaktion wird stattdessen ein Savepoint angelegt, sodass verschachtelte Transaktionen möglich sind.
- **`commit()`**: `Mysql` – bestätigt die aktive Transaktion beziehungsweise den innersten Savepoint.
- **`rollback()`**: `Mysql` – bricht die aktive Transaktion ab beziehungsweise rollt bis zum innersten Savepoint zurück.
- **`inTransaction()`**: `bool` – gibt an, ob derzeit eine Transaktion oder ein Savepoint aktiv ist.
- **`transaction(callable $callback)`**: `mixed` – führt den Callback innerhalb einer Transaktion aus und gibt dessen Rückgabewert zurück.

Codebeispiel:

```php
// Kurzform (Callback)
$this->db()->transaction(function ($db) {
    $db->update('User', ['name' => 'Hans Wurst'], ['id' => 5])->execute();
    $db->insert('UserLog', ['event' => 'rename', 'user_id' => 5])->execute();
});

// Lange Form (manuell)
$db = $this->db();
$db->beginTransaction();
try {
    $db->update('User', ['name' => 'Hans Wurst'], ['id' => 5])->execute();
    $db->insert('UserLog', ['event' => 'rename', 'user_id' => 5])->execute();
    $db->commit();
} catch (\Exception $e) {
    $db->rollback();
    throw $e;
}
```

Hinweise:

- Ein verschachtelter Aufruf von `beginTransaction()` legt einen Savepoint an. Ein Aufruf von `commit()` oder `rollback()` wirkt dann nur auf die innerste Ebene; die äußere Transaktion bleibt aktiv.
- Wirft der Callback von `transaction()` eine Exception, wird die Transaktion automatisch zurückgerollt und die ursprüngliche Exception erneut ausgelöst.
- Während der Callback von `transaction()` ausgeführt wird, ist die Fehlerbehandlung vorübergehend auf `THROW_EXCEPTIONS` umgeschaltet. Dadurch kann eine fehlerhafte Query nicht zu teilweise bestätigten Daten führen. Anschließend wird der vorherige Modus wiederhergestellt.
- **Achtung:** DDL-Statements (`CREATE`, `ALTER`, `DROP`) führen in MySQL zu einem impliziten Commit.

### Insert

Fangen wir mit dem Einfachsten an: dem Einfügen neuer Daten mithilfe des `Insert`-Query-Builders. Neben `execute()` bietet der `Insert`-Query-Builder folgende Methoden:

- **`into(string $table)`**: `Insert`
- **`values(array $values)`**: `Insert`
- **`columns(array $columns)`**: `Insert`
- **`fromSelect(Select|string $select)`**: `Insert`
- **`onDuplicateKeyUpdate(array $updateValues)`**: `Insert`
- **`ignore()`**: `Insert`
- **`replace()`**: `Insert`
- **`execute()`**: `int` – gibt bei Einzel-Inserts den neuen Primärschlüssel und bei Mehrfach-Inserts die Anzahl der betroffenen Zeilen zurück.

Codebeispiel:

```php
// Kurzform
$userId = $this->db()->insert('User', ['name' => 'Hans', 'email' => 'hans@mail.de'])->execute();

// Lange Form
$insert = $this->db()->insert();
$userId = $insert->into('User')
    ->values(['name' => 'Hans', 'email' => 'hans@mail.de'])
    ->execute();
```

Diese Beispiele entsprechen der folgenden Query:

```sql
INSERT INTO `[prefix]_User` (`name`,`email`) VALUES ("Hans","hans@mail.de");
```

Es ist auch möglich, mit einem Insert mehrere Zeilen hinzuzufügen. Es können maximal 1.000 Zeilen gleichzeitig eingefügt werden.

```php
$this->db()->insert('User')
    ->columns(['name', 'email'])
    ->values([['Hans', 'hans@mail.de'], ['Peter', 'peter@mail.de'], ['Bob', 'bob@mail.de']])
    ->execute();
```

Bei Mehrfach-Inserts werden die Werte einer Zeile den Spalten in der Reihenfolge von `columns()` zugeordnet. Ohne `columns()` kann nur eine einzelne Zeile über die Array-Schlüssel von `values()` eingefügt werden.

#### `INSERT IGNORE` und `REPLACE`

Anstatt bei einem Unique-Key-Konflikt eine Datenbank-Fehlermeldung auszulösen, kann das Einfügen entschärft werden:

- **`ignore()`**: Kollidierende Zeilen werden übersprungen (`INSERT IGNORE`).
- **`replace()`**: Die kollidierende Zeile wird gelöscht und die neue Zeile eingefügt (`REPLACE INTO`).

```php
// Kurzform
$this->db()->insert('User', ['name' => 'Hans', 'email' => 'hans@mail.de'])
    ->ignore()
    ->execute();

$this->db()->insert('User', ['name' => 'Hans', 'email' => 'hans@mail.de'])
    ->replace()
    ->execute();
```

Diese Beispiele entsprechen den folgenden Queries:

```sql
INSERT IGNORE INTO `[prefix]_User` (`name`,`email`) VALUES ("Hans","hans@mail.de");
REPLACE INTO `[prefix]_User` (`name`,`email`) VALUES ("Hans","hans@mail.de");
```

#### Einfügen oder Aktualisieren (`ON DUPLICATE KEY UPDATE`)

Anstatt kollidierende Zeilen zu ignorieren, kann bei einem Unique-Key-Konflikt die vorhandene Zeile aktualisiert werden:

```php
// Kurzform
$userId = $this->db()->insert('User', ['name' => 'Hans', 'email' => 'hans@mail.de'])
    ->onDuplicateKeyUpdate(['email' => 'hans@mail.de'])
    ->execute();

// Lange Form mit Expression-Werten (siehe unten)
$insert = $this->db()->insert('User', ['name' => 'Hans', 'counter' => 1]);
$insert->onDuplicateKeyUpdate([
    'name' => $insert->expr('VALUES(name)'),
    'counter' => $insert->expr('counter + 1'),
]);
$userId = $insert->execute();
```

Diese Beispiele entsprechen den folgenden Queries:

```sql
INSERT INTO `[prefix]_User` (`name`,`email`) VALUES ("Hans","hans@mail.de") ON DUPLICATE KEY UPDATE `email` = "hans@mail.de";
INSERT INTO `[prefix]_User` (`name`,`counter`) VALUES ("Hans","1") ON DUPLICATE KEY UPDATE `name` = VALUES(name),`counter` = counter + 1;
```

Hinweise:

- Ein einfacher `null`-Wert in `onDuplicateKeyUpdate()` wird übersprungen; der vorhandene Wert bleibt dann erhalten.
- Die Kombination von `replace()` und `onDuplicateKeyUpdate()` ist kein gültiges SQL und wird mit einer Exception abgelehnt.
- Liefert `execute()` bei einem Upsert `lastInsertId`, ist dieser Wert bei einer neuen Zeile der neue Primärschlüssel. Bei der Aktualisierung einer vorhandenen Zeile ist es dagegen nur der zuletzt auf der Verbindung erzeugte Wert, nicht die ID der aktualisierten Zeile. Wer die ID in beiden Fällen benötigt, kann im Update-Wert zum Beispiel `'id' => $insert->expr('LAST_INSERT_ID(id)')` angeben.

#### Expression-Werte (rohes SQL)

Die Werte in `values()` und `onDuplicateKeyUpdate()` dürfen neben Skalaren auch `\Ilch\Database\Mysql\Expression\Expression`-Objekte sein, die mit der `expr()`-Methode des Query-Builders erzeugt werden. Diese werden als rohes SQL in die Query übernommen und ermöglichen so die Verwendung von MySQL-Funktionen und Ausdrücken:

```php
$insert = $this->db()->insert('User');
$insert->values([
    'name' => 'Hans',
    'created' => $insert->expr('NOW()'),
    'deleted' => $insert->expr('NULL'),
])->execute();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
INSERT INTO `[prefix]_User` (`name`,`created`,`deleted`) VALUES ("Hans",NOW(),NULL);
```

Hinweis: Ein einfacher `null`-Wert wird übersprungen, sodass der Standardwert der Spalte verwendet wird. Ein explizites `NULL` muss über `expr('NULL')` angegeben werden.

#### Einfügen aus `SELECT` (`fromSelect`)

Anstatt fester Werte können die einzufügenden Zeilen auch aus einer `SELECT`-Query stammen. Wird ein `Select`-Objekt übergeben, wird die daraus erzeugte Query verwendet. Ein String wird unverändert als rohes SQL übernommen:

```php
// Kurzform
$this->db()->insert('UserCopy')
    ->fromSelect($this->db()->select(null, 'User'))
    ->execute();

// Lange Form mit Spaltenbeschränkung
$insert = $this->db()->insert('UserCopy');
$insert->columns(['name', 'email'])
    ->fromSelect($this->db()->select(['name', 'email'], 'User'))
    ->execute();
```

Diese Beispiele entsprechen den folgenden Queries:

```sql
INSERT INTO `[prefix]_UserCopy` SELECT * FROM `[prefix]_User`;
INSERT INTO `[prefix]_UserCopy` (`name`,`email`) SELECT `name`,`email` FROM `[prefix]_User`;
```

Hinweis: `fromSelect()` kann nicht mit `values()` kombiniert werden. Es lässt sich jedoch mit `columns()`, `ignore()`, `replace()` und `onDuplicateKeyUpdate()` kombinieren.

### Delete

Kommen wir zum nächsten QueryBuilder: `Delete`. Beim Löschen kann optional eine Bedingung angegeben werden, denn in der Regel möchte man nicht alle Daten einer Tabelle löschen. Dafür gibt es die Methode `where()`.

Methoden:

- **`from(string $table)`**: `Delete`
- **`join(string|array $table, string|array $conditions, string $type = Join::INNER)`**: `Delete`
- **`where(array $where)`**: `Delete`
- **`limit(int $limit)`**: `Delete`
- **`execute()`**: `int` – gibt die Anzahl der gelöschten Zeilen zurück.

Codebeispiel:

```php
// Kurzform
$deleted = $this->db()->delete('User', ['name' => 'Hans'])->execute();

// Lange Form
$delete = $this->db()->delete();
$deleted = $delete->from('User')
    ->where(['name' => 'Hans'])
    ->execute();
```

Diese Beispiele entsprechen der folgenden Query:

```sql
DELETE FROM `[prefix]_User` WHERE `name` = "Hans";
```

#### Mehrtabellen-DELETE (Joins) und LIMIT

Wird ein Join angegeben, wird die MySQL-Mehrtabellenform `DELETE <Tabelle> FROM <Tabelle> JOIN ...` erzeugt. Gelöscht werden die Zeilen der Tabelle aus `from()`, für die die Join-Bedingung erfüllt ist. Die `where`-Bedingung darf sich dabei auch auf die per Join verknüpfte Tabelle beziehen:

```php
// Lange Form
$delete = $this->db()->delete();
$deleted = $delete->from('User')
    ->join('Group', 'User.group_id = Group.id')
    ->where(['Group.name' => 'Admins'])
    ->execute();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
DELETE `[prefix]_User` FROM `[prefix]_User` INNER JOIN `[prefix]_Group` ON `User`.`group_id` = `Group`.`id` WHERE `Group`.`name` = "Admins";
```

Zusätzlich kann die Anzahl der zu löschenden Zeilen mit `limit()` begrenzt werden:

```php
$deleted = $this->db()->delete('User', ['name' => 'Hans'])
    ->limit(10)
    ->execute();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
DELETE FROM `[prefix]_User` WHERE `name` = "Hans" LIMIT 10;
```

Hinweis: `limit()` wird bei einem Mehrtabellen-DELETE mit Joins nicht unterstützt und löst eine Exception aus.

### Update

Kommen wir nun zum `Update`-Query-Builder. Mit ihm lassen sich die zu ändernden Daten und die entsprechenden Bedingungen angeben.

Methoden:

- **`table(string|array $table)`**: `Update`; kann auch ein Array mit einem Alias als Schlüssel entgegennehmen, damit die `SET`-Spalten mit dem Alias qualifiziert werden können.
- **`values(array $values)`**: `Update`
- **`join(string|array $table, string|array $conditions, string $type = Join::INNER)`**: `Update`
- **`where(array $where)`**: `Update`
- **`orderBy(array $order)`**: `Update`
- **`limit(int $limit)`**: `Update`
- **`ignore()`**: `Update`
- **`execute()`**: `int` – gibt die Anzahl der geänderten Zeilen zurück.

Codebeispiel:

```php
// Kurzform
$updated = $this->db()->update('User', ['name' => 'Hans Wurst'], ['name' => 'Hans'])->execute();

// Lange Form
$update = $this->db()->update();
$updated = $update->table('User')
    ->values(['name' => 'Hans Wurst'])
    ->where(['name' => 'Hans'])
    ->execute();
```

Diese Beispiele entsprechen der folgenden Query:

```sql
UPDATE `[prefix]_User` SET `name` = "Hans Wurst" WHERE `name` = "Hans";
```

Hinweis: Bei `Select` heißt die Sortierungsmethode `order()`, bei `Update` dagegen `orderBy()`.

#### Expression-Werte (rohes SQL)

Wie bei `Insert` dürfen die Werte in `values()` auch `\Ilch\Database\Mysql\Expression\Expression`-Objekte sein, die mit `expr()` erzeugt werden. Diese werden als rohes SQL übernommen:

```php
$update = $this->db()->update('User');
$update->values([
    'name' => 'Hans Wurst',
    'counter' => $update->expr('counter + 1'),
    'updated' => $update->expr('NOW()'),
])
->where(['name' => 'Hans'])
->execute();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
UPDATE `[prefix]_User` SET `name` = "Hans Wurst",`counter` = counter + 1,`updated` = NOW() WHERE `name` = "Hans";
```

Hinweis: Ein einfacher `null`-Wert wird wie bisher übersprungen. Ein explizites `NULL` muss über `expr('NULL')` angegeben werden.

#### Mehrtabellen-UPDATE (Joins)

Wird ein Join angegeben, wird die Mehrtabellenform erzeugt. Die Spaltennamen in `values()` und in `where()` dürfen dabei mit dem Tabellennamen oder einem Alias qualifiziert werden:

```php
$update = $this->db()->update()
    ->table('User')
    ->values(['User.name' => 'Hans Wurst'])
    ->join('Group', 'User.group_id = Group.id')
    ->where(['Group.name' => 'Admins'])
    ->execute();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
UPDATE `[prefix]_User` INNER JOIN `[prefix]_Group` ON `User`.`group_id` = `Group`.`id` SET `User`.`name` = "Hans Wurst" WHERE `Group`.`name` = "Admins";
```

#### Sortierung, Limit und UPDATE IGNORE

Eine `UPDATE`-Query kann zusätzlich mit `orderBy()` sortiert und mit `limit()` auf eine bestimmte Anzahl von Zeilen begrenzt werden. Mit `ignore()` wird daraus ein `UPDATE IGNORE`. Dabei werden Zeilen, die einen Unique-Constraint verletzen würden, übersprungen, anstatt eine Fehlermeldung auszulösen:

```php
// Kurzform
$updated = $this->db()->update('User', ['points' => 10], ['level >' => 5])
    ->orderBy(['id' => 'ASC'])
    ->limit(5)
    ->execute();

// UPDATE IGNORE
$updated = $this->db()->update('User', ['name' => 'Hans'])
    ->ignore()
    ->execute();
```

Diese Beispiele entsprechen den folgenden Queries:

```sql
UPDATE `[prefix]_User` SET `points` = "10" WHERE `level` > "5" ORDER BY `id` ASC LIMIT 5;
UPDATE IGNORE `[prefix]_User` SET `name` = "Hans";
```

### Select und Result

Kommen wir nun zum komplexesten QueryBuilder: `Select`. Damit lassen sich auch Queries mit Joins und `GROUP BY` erzeugen. Beim Ausführen der Query wird ein `Result`-Objekt zurückgegeben, das in diesem Kapitel näher vorgestellt wird.

Methoden:

- **`from(string|array|Select $table)`**: `Select`; ein `Select`-Objekt kann auch als abgeleitete Tabelle übergeben werden (als Array mit Alias, siehe „Abgeleitete Tabellen“).
- **`fields(string|array $fields, bool $replace = true)`**: `Select`; bei `$replace = false` werden die Felder an die bestehende Feldliste angehängt.
- **`distinct(bool $distinct = true)`**: `Select`
- **`where(array|CompositePart $where, string $type = 'and')`**: `Select`; `$where` ist ein Array oder ein Baustein (`comp()`, `andX()` oder `orX()`, siehe „Gemeinsame Grundlagen“).
- **`andWhere(array|CompositePart $where)`**: `Select`
- **`orWhere(array|CompositePart $where)`**: `Select`
- **`order(array $order)`**: `Select`
- **`limit(int|array $limit)`**: `Select`
- **`offset(int $offset)`**: `Select`
- **`page(int $page)`**: `Select`
- **`join(string|array|Select $table, string|array $conditions, string $type = Join::INNER, array $fields = null)`**: `Select`
- **`createJoin(string|array $table, string $type = Join::INNER)`**: `Join`
- **`addJoin(Join $join)`**: `Select`
- **`group(array $fields, bool $replace = true)`**: `Select`
- **`having(array|CompositePart $having, string $type = 'and')`**: `Select`
- **`useFoundRows(bool $useFoundRows = true)`**: `Select`
- **`forUpdate()`**: `Select`
- **`forShare()`**: `Select`
- **`union(Select $other, bool $all = false)`**: `Select`
- **`execute()`**: `Result` – gibt ein Ergebnisobjekt zurück.

Ein erstes, einfaches Beispiel:

```php
// Kurzform
$result = $this->db()->select(['name', 'email'], 'User', ['id' => 5])
    ->execute();

// Lange Form
$select = $this->db()->select();
$result = $select->fields(['name', 'email'])
    ->from('User')
    ->where(['id' => 5])
    ->execute();
```

Diese Beispiele entsprechen der folgenden Query:

```sql
SELECT `name`,`email` FROM `[prefix]_User` WHERE `id` = "5";
```

#### Result

Mit dem `Result`-Objekt lässt sich das Ergebnis der Query auslesen. Es bietet folgende Methoden:

- **`getMysqliResult()`**: `mysqli_result`
- **`fetchCell(int|string $name = null)`**: `string|false|null` – gibt den Inhalt der nächsten Zelle zurück. Dabei wird die Zeile verbraucht.
- **`getField(int|string $name = null)`**: `string|false|null` – gibt den Inhalt eines Feldes der aktuellen Zeile zurück, ohne die Zeile zu verbrauchen. Der Zeiger bleibt stehen, sodass der nächste `fetch`-Aufruf dieselbe Zeile erneut liest. Gibt `false` zurück, wenn das Feld im Ergebnis nicht vorhanden ist, und `null`, wenn keine Zeilen mehr übrig sind.
- **`fetchArray(int $type = Result::BOTH)`**: `array|null` – gibt das nächste Array zurück, je nach `$type` indiziert, assoziativ oder in beiden Formen.
- **`fetchRow()`**: `array|null` – gibt die nächste Zeile als indiziertes Array zurück (mit numerischen Schlüsseln).
- **`fetchAssoc()`**: `array|null` – gibt die nächste Zeile als assoziatives Array zurück (mit Spaltennamen als Schlüsseln).
- **`fetchObject(string $className = null)`**: `object|stdClass|null` – gibt die nächste Zeile als Objekt zurück.
- **`fetchRows(string $keyField = null, int $type = Result::ASSOC)`**: `array[]` – gibt alle Ergebniszeilen als Arrays zurück, optional indiziert über `$keyField`.
- **`fetchList(string $field = null, string $keyField = null)`**: `string[]` – gibt ein Array mit den Werten einer Spalte aus allen Zeilen zurück, optional indiziert über `$keyField`.
- **`getNumRows()`**: `int` – gibt die Anzahl der Ergebniszeilen zurück.
- **`getFieldCount()`**: `int` – gibt die Anzahl der Spalten im Ergebnis zurück.
- **`getFieldNames()`**: `string[]` – gibt die Spaltennamen des Ergebnisses zurück.
- **`setCurrentRow(int $position)`**: `bool` – setzt die interne Position der aktuellen Zeile in der Ergebnismenge.
- **`getFoundRows()`**: `int` – gibt die Gesamtzahl der Zeilen zurück, auf die die `where`-Bedingung zutrifft, unabhängig von `limit()`, sofern `Select::useFoundRows()` gesetzt wurde. Dafür wird bei `execute()` zusätzlich eine `COUNT`-Query ausgeführt. Bei einer `GROUP BY`-Gruppierung wird die Anzahl der Gruppen gezählt. Ohne `useFoundRows()` gibt die Methode `0` zurück.

Sehen wir uns anhand der vorherigen `Select`-Query einige Beispiele an. Nehmen wir an, die Zeile enthält folgende Werte:

- `name` → `'Hans'`
- `email` → `'hans@mail.de'`

Jeder Aufruf einer Funktion, die eine Zeile ausliest, springt zur nächsten Zeile des Ergebnisses. Am Ende der Ergebnismenge wird `null` zurückgegeben. Die folgenden Beispiele sind jeweils unabhängig voneinander zu betrachten.

```php
// fetchCell
$name  = $result->fetchCell();                 // -> 'Hans'
$name  = $result->fetchCell(0);                // -> 'Hans'
$name  = $result->fetchCell('name');           // -> 'Hans'
$email = $result->fetchCell(1);                // -> 'hans@mail.de'
$email = $result->fetchCell('email');          // -> 'hans@mail.de'
$invalid = $result->fetchCell('gibtsnicht');   // -> false

// getField (verbraucht die Zeile nicht; der Zeiger bleibt auf der aktuellen Zeile stehen)
$name  = $result->getField();                  // -> 'Hans'
$name  = $result->getField('name');            // -> 'Hans' (gleiche Zeile)
$name  = $result->getField(0);                 // -> 'Hans' (gleiche Zeile)
$invalid = $result->getField('gibtsnicht');    // -> false

// fetchArray
$array = $result->fetchArray();                // -> [0 => 'Hans', 1 => 'hans@mail.de', 'name' => 'Hans', 'email' => 'hans@mail.de']

// fetchRow
$array = $result->fetchRow();                  // -> [0 => 'Hans', 1 => 'hans@mail.de']

// fetchAssoc
$array = $result->fetchAssoc();                // -> ['name' => 'Hans', 'email' => 'hans@mail.de']

// fetchObject
$array = $result->fetchObject();               // -> stdClass('name' => 'Hans', 'email' => 'hans@mail.de')

// fetchRows
$array = $result->fetchRows();                 // -> [0 => ['name' => 'Hans', 'email' => 'hans@mail.de']]
$array = $result->fetchRows('name');           // -> ['Hans' => ['name' => 'Hans', 'email' => 'hans@mail.de']]

// fetchList
$list  = $result->fetchList();                 // -> [0 => 'Hans']
$list  = $result->fetchList('name');           // -> [0 => 'Hans']
$list  = $result->fetchList('email');          // -> [0 => 'hans@mail.de']
$list  = $result->fetchList('name', 'email');  // -> ['hans@mail.de' => 'Hans']

// getNumRows
$count = $result->getNumRows();                // -> 1

// getFieldCount
$fields = $result->getFieldCount();            // -> 2

// getFieldNames
$names = $result->getFieldNames();             // -> ['name', 'email']
```

Kommen wir zurück zum `Select`-Query-Builder und sehen uns komplexere Queries an.

#### Funktionen

Wenn neben Feldern auch eine MySQL-Funktion wie `COUNT` oder `SUM` verwendet werden soll, ist das ebenfalls möglich. Wird in einem Feld ein `(` gefunden, wird angenommen, dass es sich um eine Funktion handelt; Anführungszeichen werden dann nicht gesetzt.

```php
// Kurzform
$result = $this->db()->select('COUNT(*)', 'User')
    ->execute();

// Lange Form
$select = $this->db()->select();
$result = $select->fields('COUNT(*)')
    ->from('User')
    ->execute();
```

Diese Beispiele entsprechen der folgenden Query:

```sql
SELECT COUNT(*) FROM `[prefix]_User`;
```

#### Verwendung von Aliasen

Tabellen und Felder können Aliase erhalten. In beiden Fällen lässt sich der Alias als Array-Schlüssel angeben. Feldnamen können, wie in MySQL, mit einem Alias oder Tabellennamen qualifiziert werden. Besonders nützlich ist das bei Joins.

Hinweis: Die Kurzform von `select()` akzeptiert für die Tabelle nur einen String. Tabellen-Aliase werden in der Langform mit `from(['alias' => 'Tabelle'])` angegeben.

```php
// Lange Form
$select = $this->db()->select();
$result = $select->fields(['userId' => 'u.id', 'userName' => 'u.name'])
    ->from(['u' => 'User'])
    ->execute();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
SELECT `u`.`id` AS `userId`,`u`.`name` AS `userName` FROM `[prefix]_User` AS `u`;
```

#### DISTINCT

Mit `distinct()` wird die Feldliste mit dem `DISTINCT`-Keyword versehen, sodass doppelte Zeilen zusammengefasst werden:

```php
// Lange Form
$select = $this->db()->select()
    ->from('User')
    ->fields(['name'])
    ->distinct();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
SELECT DISTINCT `name` FROM `[prefix]_User`;
```

`distinct()` ist auch mit der impliziten Feldliste (`*`) möglich:

```php
$select = $this->db()->select()
    ->from('User')
    ->distinct();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
SELECT DISTINCT * FROM `[prefix]_User`;
```

Hinweis: `distinct()` darf nicht mit einer Feldliste kombiniert werden, die bereits `DISTINCT` enthält (z. B. `fields('DISTINCT id, name')`), da das Keyword sonst doppelt ausgegeben würde.

#### Komplexere Bedingungen – andere Operatoren als `=`

Natürlich lassen sich mit dem Query-Builder auch komplexere Bedingungen erstellen. Diese stehen bei allen QueryBuildern zur Verfügung (siehe „Gemeinsame Grundlagen“). Der Operator kann zusammen mit dem Feldnamen als Schlüssel angegeben werden. Mehrere Bedingungen werden mit `AND` verknüpft.

```php
// Lange Form
$select = $this->db()->select();
$result = $select->from(['u' => 'User'])
    ->where(['u.id >' => 5, 'u.id <=' => 10])
    ->execute();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
SELECT * FROM `[prefix]_User` AS `u` WHERE (`u`.`id` > "5" AND `u`.`id` <= "10");
```

Gültige Vergleichsoperatoren:

| Operator | Bedeutung |
|---|---|
| `=` | gleich |
| `<=` | kleiner oder gleich |
| `>=` | größer oder gleich |
| `<` | kleiner |
| `>` | größer |
| `!=` | ungleich |
| `<>` | ungleich |
| `LIKE` | Zeichenkettenvergleich |
| `NOT LIKE` | verneinter Zeichenkettenvergleich |
| `IS` | ist `NULL` (der angegebene Wert wird ignoriert) |
| `IS NOT` | ist nicht `NULL` (der angegebene Wert wird ignoriert) |
| `REGEXP` | regulärer Ausdruck |
| `NOT REGEXP` | verneinter regulärer Ausdruck |
| `IN` | Wert ist in der Liste (Array-Wert) oder in der Unterabfrage (`Select`-Wert) enthalten |
| `NOT IN` | Wert ist nicht in der Liste oder Unterabfrage enthalten |
| `BETWEEN` | Wert liegt zwischen zwei Werten (Array mit genau zwei Skalaren) |
| `NOT BETWEEN` | Wert liegt nicht zwischen zwei Werten |
| `EXISTS` | Unterabfrage (`Select`-Wert) liefert mindestens eine Zeile; wird ohne linke Seite ausgegeben |
| `NOT EXISTS` | Unterabfrage (`Select`-Wert) liefert keine Zeile; wird ohne linke Seite ausgegeben |

#### Komplexere Bedingungen – ODER-Bedingungen

Bedingungen lassen sich auch mit `OR` verknüpfen. Dafür gibt es mehrere Möglichkeiten:

```php
// QueryBuilder initialisieren
$select = $this->db()->select();
$select->from(['u' => 'User']);

// 1. Variante: setzt die Bedingungen neu (vorhandene Bedingungen werden überschrieben)
$select->where(['u.id >' => 5, 'u.id <=' => -10], 'or');

// 2. Variante: verknüpft die angegebenen Bedingungen per OR mit den bereits gesetzten Bedingungen
$select->orWhere(['u.id >' => 5, 'u.id <=' => -10]);

// 3. Variante: setzt die Bedingungen neu (vorhandene Bedingungen werden überschrieben)
$select->where([$select->orX(['u.id >' => 5, 'u.id <=' => -10])]);

// Ergebnis erzeugen
$result = $select->execute();
```

Diese Beispiele entsprechen der folgenden Query:

```sql
SELECT * FROM `[prefix]_User` AS `u` WHERE (`u`.`id` > "5" OR `u`.`id` <= "-10");
```

#### Komplexere Bedingungen – verschachtelte Bedingungen mit AND und OR

Bedingungen lassen sich beliebig verschachteln – auch deutlich stärker, als es das folgende Beispiel zeigt:

```php
// QueryBuilder initialisieren
$select = $this->db()->select();
$select->from(['u' => 'User']);

// 1. Variante: nachträgliches Hinzufügen weiterer Bedingungen
// Achtung: Reihenfolge der Aufrufe beachten
$select->where(['u.id >' => 5, 'u.id <=' => -10], 'or');
$select->andWhere(['u.age >' => 20]);

// 2. Variante: Bedingungen vollständig zusammensetzen und setzen
$select->where([$select->orX(['u.id >' => 5, 'u.id <=' => -10]), 'u.age >' => 20]);

// Ergebnis erzeugen
$result = $select->execute();
```

Diese Beispiele entsprechen der folgenden Query:

```sql
SELECT * FROM `[prefix]_User` AS `u` WHERE ((`u`.`id` > "5" OR `u`.`id` <= "-10") AND `u`.`age` > "20");
```

#### Komplexere Bedingungen – Intervalle (`BETWEEN` / `NOT BETWEEN`)

Mit `BETWEEN` und `NOT BETWEEN` lässt sich prüfen, ob ein Wert innerhalb eines Intervalls liegt. Der Wert muss ein Array mit genau zwei Skalaren sein. Andernfalls wird eine Exception ausgelöst:

```php
// Kurzform
$result = $this->db()->select(null, 'User', ['age BETWEEN' => [18, 65]])
    ->execute();

// Lange Form (auch als eigene Vergleichsbedingung mit comp() möglich)
$select = $this->db()->select();
$result = $select->from('User')
    ->where([$select->comp('age NOT BETWEEN', [18, 65])])
    ->execute();
```

Diese Beispiele entsprechen den folgenden Queries:

```sql
SELECT * FROM `[prefix]_User` WHERE `age` BETWEEN "18" AND "65";
SELECT * FROM `[prefix]_User` WHERE `age` NOT BETWEEN "18" AND "65";
```

#### Komplexere Bedingungen – reguläre Ausdrücke (`REGEXP` / `NOT REGEXP`)

Mit `REGEXP` und `NOT REGEXP` lassen sich Zeichenketten anhand regulärer Ausdrücke filtern. Das Muster wird wie jeder andere Wert maskiert:

```php
// Kurzform
$result = $this->db()->select(null, 'User', ['name REGEXP' => '^h.*$'])
    ->execute();
```

Dieses Beispiel entspricht der folgenden Query:

```sql
SELECT * FROM `[prefix]_User` WHERE `name` REGEXP "^h.*$";
```

#### Komplexere Bedingungen – Unterabfragen (`IN`, `EXISTS`, `NOT EXISTS`)

Als Wert einer Bedingung kann auch ein `Select`-Objekt angegeben werden. Es wird dann als Unterabfrage der Form `(SELECT ...)` auf der rechten Seite der Bedingung ausgegeben:

```php
// IN mit Unterabfrage
$sub = $this->db()->select('id', 'Group')
    ->where(['name' => 'Admins']);

$result = $this->db()->select(null, 'User', ['group_id IN' => $sub])
    ->execute();

// EXISTS mit korrelierter Unterabfrage
$exists = $this->db()->select('Group.id', 'Group')
    ->where(['Group.id = User.id']);

$result = $this->db()->select(null, 'User', ['EXISTS' => $exists])
    ->execute();

// NOT EXISTS
$result = $this->db()->select(null, 'User', ['NOT EXISTS' => $exists])
    ->execute();
```

Diese Beispiele entsprechen den folgenden Queries:

```sql
SELECT * FROM `[prefix]_User` WHERE `group_id` IN (SELECT `id` FROM `[prefix]_Group` WHERE `name` = "Admins");
SELECT * FROM `[prefix]_User` WHERE EXISTS (SELECT `Group`.`id` FROM `[prefix]_Group` WHERE `Group`.`id` = `User`.`id`);
SELECT * FROM `[prefix]_User` WHERE NOT EXISTS (SELECT `Group`.`id` FROM `[prefix]_Group` WHERE `Group`.`id` = `User`.`id`);
```

Hinweise:

- Bei `EXISTS` und `NOT EXISTS` wird keine linke Seite ausgegeben; der Schlüssel der Bedingung enthält nur den Operator.
- Als Vergleichsoperatoren mit einer Unterabfrage sind `=`, `<>`, `!=`, `<`, `>`, `<=`, `>=`, `IN` und `NOT IN` möglich. Bei `=` und den anderen Einzelvergleichen muss die Unterabfrage genau eine Zeile liefern.
- Ein Array als Wert erzeugt eine `IN`-Liste. Zum Beispiel ergibt `where(['id' => [1, 2, 3]])` die Bedingung `id IN ("1", "2", "3")`. Mit einem Ungleichheitsoperator (`!=` oder `<>`) wird daraus `NOT IN`.

#### Sortierung

```
// Kurzform (direkt beim Aufruf von select())
$select = $this->db()->select(null, 'User', null, ['name' => 'DESC']);

// Lange Variante
$select = $this->db()->select()
    ->from('User')
    ->order(['name' => 'DESC']);
```

Diese Beispiele entsprechen folgender Abfrage:

~~~
SELECT * FROM `[prefix]_User` ORDER BY `name` DESC;
~~~

Natürlich können mehrere Sortierkriterien angegeben werden.

#### Verwendung von Limit, Offset und Page

Kommen wir wieder zur Auswahl von Bereichen mithilfe von `limit()` und den zugehörigen Methoden.

```
// Kurzform (direkt beim Aufruf von select())
$select = $this->db()->select(null, 'User', null, null, 5);

// Lange Variante
$select = $this->db()->select()
    ->from('User')
    ->limit(5);
```

Diese Beispiele entsprechen folgender Abfrage:

~~~
SELECT * FROM `[prefix]_User` LIMIT 5;
~~~

Es ist auch möglich, einen bestimmten Bereich auszuwählen. Dafür gibt es mehrere Möglichkeiten:

```
// Kurzform (direkt beim Aufruf von select())
$select = $this->db()->select(null, 'User', null, null, [20, 10]);

// Lange Variante – nur mit limit() (Offset 20 und Limit 10)
$select = $this->db()->select()
    ->from('User')
    ->limit([20, 10]);

// Lange Variante – mit limit() und offset()
$select = $this->db()->select()
    ->from('User')
    ->limit(10)
    ->offset(20);

// Lange Variante – mit limit() und page()
$select = $this->db()->select()
    ->from('User')
    ->limit(10)
    ->page(3);
```

Diese Beispiele entsprechen folgender Abfrage:

~~~
SELECT * FROM `[prefix]_User` LIMIT 20, 10;
~~~

Hinweise:

- `limit()` mit dem Array `[20, 10]` bedeutet Offset 20 und Limit 10. Das erzeugt dasselbe SQL wie `limit(10)` mit `offset(20)` oder `page(3)`.
- `page($n)` berechnet das Offset nach der Formel `(n − 1) × limit`. Bei `limit(10)` ergibt `page(3)` also `LIMIT 20, 10` – die dritte Seite mit jeweils 10 Zeilen.
- Wenn `offset()` und `page()` gleichzeitig gesetzt sind, hat `offset()` Vorrang; `page()` wird dann ignoriert.
- `page()` hat ohne `limit()` keine Wirkung: Es wird keine `LIMIT`-Klausel ausgegeben, und die Abfrage liefert alle Zeilen. `page()` ist nur in Verbindung mit `limit()` sinnvoll.
- `offset()` ohne `limit()` ergibt `LIMIT <offset>, 99999999` und liefert damit alle Zeilen ab dem angegebenen Offset.

#### Gruppierung (GROUP BY)

Die Gruppierung ist nur in der langen Variante verfügbar. Der QueryBuilder kann aber auch über `select()` vorkonfiguriert werden. Die Felder können wie bei `fields()` angegeben werden. Mit dem optionalen zweiten Parameter `$replace = false` werden sie an die bestehende Gruppenliste angehängt, statt diese zu ersetzen.

```
// Lange Variante
$select = $this->db()->select()
    ->from('User')
    ->group(['name']);
```

Dieses Beispiel entspricht folgender Abfrage:

~~~
SELECT * FROM `[prefix]_User` GROUP BY `name`;
~~~

Es können auch Funktionen wie `MONTH()` oder `MAX()` verwendet werden. Wird in einem Feld ein Funktionsaufruf erkannt, werden dafür keine Anführungszeichen gesetzt.

#### HAVING

Nach einer Gruppierung können die Gruppen mit `having()` gefiltert werden. Im Gegensatz zu `where()`, das auf die Zeilen vor der Gruppierung angewendet wird, prüft `having()` die gruppierten Werte:

```
// Lange Variante
$select = $this->db()->select()
    ->from('Article')
    ->group(['category']);

$select->having($select->expr('COUNT(*) > 1'));
```

Dieses Beispiel entspricht folgender Abfrage:

~~~
SELECT * FROM `[prefix]_Article` GROUP BY `category` HAVING COUNT(*) > 1;
~~~

Mehrere Bedingungen können als Array angegeben werden; sie werden mit `AND` (oder `OR`) verknüpft. Einzelne Bedingungen lassen sich mit `comp()` bilden. Wie bei `andWhere()` und `orWhere()` können Bedingungen außerdem nachträglich mit `orHaving()` und `andHaving()` hinzugefügt werden:

```
$select->having([
    $select->expr('COUNT(*) > 1'),
    $select->comp('SUM(`amount`) >', 100),
]);
```

Dieses Beispiel entspricht folgender Abfrage:

~~~
SELECT * FROM `[prefix]_Article` GROUP BY `category` HAVING (COUNT(*) > 1 AND SUM(`amount`) > "100");
~~~

Hinweise:

- `having()` ist nur für SELECT-Abfragen gültig. Bei UPDATE- und DELETE-Abfragen wird eine Exception geworfen.
- Die `HAVING`-Klausel wird nach `WHERE` und `GROUP BY`, aber vor `ORDER BY` und `LIMIT` ausgegeben.
- `expr()` erzeugt einen Expression-Wert, der als rohes SQL übernommen wird (siehe „Expression-Werte“).
- `orHaving()` und `andHaving()` verhalten sich wie `orWhere()` und `andWhere()`: Wird eine dieser Methoden auf eine einzelne `having()`-Bedingung angewendet, die kein Array ist (zum Beispiel eine einzelne `expr()`-Bedingung), wird diese ersetzt, statt ergänzt.

#### UNION

Mehrere SELECT-Abfragen können mit `union()` zu einer UNION-Abfrage zusammengefasst werden. Der Select, auf dem `union()` aufgerufen wird, ist der erste Operand. Weitere Operanden werden in der Reihenfolge der Aufrufe angehängt:

```
// Lange Variante
$select = $this->db()->select('name', 'User');
$other = $this->db()->select('name', 'Guest');

$result = $select->union($other)->execute();        // UNION: doppelte Zeilen werden zusammengeführt
$result = $select->union($other, true)->execute();  // UNION ALL: alle Zeilen bleiben erhalten
```

Diese Beispiele entsprechen folgenden Abfragen:

~~~
((SELECT `name` FROM `[prefix]_User`)) UNION ((SELECT `name` FROM `[prefix]_Guest`));
((SELECT `name` FROM `[prefix]_User`)) UNION ALL ((SELECT `name` FROM `[prefix]_Guest`));
~~~

Hinweise:

- Jeder Operand wird in Klammern ausgegeben. Eigene `ORDER BY`- und `LIMIT`-Klauseln eines Operanden bleiben innerhalb seiner Klammern. Die `ORDER BY`- und `LIMIT`-Klauseln des Selects, auf dem `union()` aufgerufen wurde, werden erst nach dem letzten Operanden angewendet.
- Auch die Zeilensperren-Klausel eines Operanden (`forUpdate()` oder `forShare()`) bleibt innerhalb seiner Klammern. Eine Sperren-Klausel am Ende einer UNION-Abfrage würde ungültiges SQL ergeben.
- Die Anzahl der Spalten muss bei allen Operanden übereinstimmen. Dies wird von der Datenbank zur Laufzeit geprüft.

#### Zeilensperren (FOR UPDATE / LOCK IN SHARE MODE)

Innerhalb einer Transaktion (siehe „Transaktionen“) können die ausgewählten Zeilen gesperrt werden:

```
// Exklusive Sperre
$select = $this->db()->select()
    ->from('User')
    ->where(['id' => 5])
    ->forUpdate();

// Lesesperre
$select = $this->db()->select()
    ->from('User')
    ->where(['id' => 5])
    ->forShare();
```

Diese Beispiele entsprechen folgenden Abfragen:

~~~
SELECT * FROM `[prefix]_User` WHERE `id` = "5" FOR UPDATE;
SELECT * FROM `[prefix]_User` WHERE `id` = "5" LOCK IN SHARE MODE;
~~~

Hinweise:

- Die Sperre gilt bis zum `commit()` oder `rollback()` der umgebenden Transaktion.
- Bei InnoDB werden auch die Zeilen der über Joins verknüpften Tabellen gesperrt.
- `forUpdate()` und `forShare()` schließen sich gegenseitig aus. Wird die jeweils andere Methode bereits verwendet, wird eine Exception geworfen.
- Es wird `LOCK IN SHARE MODE` statt `FOR SHARE` ausgegeben, da Letzteres erst ab MySQL 8.0 beziehungsweise MariaDB 10.9 verfügbar ist.
- Die Klausel wird nach `ORDER BY`, `LIMIT` und `offset` ausgegeben.

#### Abgeleitete Tabellen (SELECT als FROM- oder JOIN-Quelle)

`from()` und `join()` akzeptieren auch Select-Objekte, die als abgeleitete Tabellen (Inline-Views) ausgegeben werden. Ein Select muss dafür immer als Array mit einem Alias angegeben werden, da MySQL für abgeleitete Tabellen einen Alias verlangt. Ein Select ohne String-Alias wird mit einer Exception abgelehnt:

```
// Als FROM-Quelle
$inner = $this->db()->select(['id', 'counter'], 'Source');

$select = $this->db()->select()
    ->from(['sub' => $inner])
    ->where(['sub.counter >' => 5]);

// Als JOIN-Ziel
$inner = $this->db()->select(['id', 'name'], 'Source');

$select = $this->db()->select()
    ->from(['u' => 'User'])
    ->join(['sub' => $inner], 'u.id = sub.id');
```

Diese Beispiele entsprechen folgenden Abfragen:

~~~
SELECT * FROM (SELECT `id`,`counter` FROM `[prefix]_Source`) AS `sub` WHERE `sub`.`counter` > "5";
SELECT * FROM `[prefix]_User` AS `u` INNER JOIN (SELECT `id`,`name` FROM `[prefix]_Source`) AS `sub` ON `u`.`id` = `sub`.`id`;
~~~

Hinweis: In Bedingungsfeldern kann der Alias der abgeleiteten Tabelle verwendet werden.

#### Joins

Kommen wir abschließend zu Joins, einem der komplexeren Themen. Für die Join-Typen sollten die Konstanten der Join-Klasse verwendet werden. Der Kürze halber verwende ich in den Beispielen direkt die String-Werte, also `'INNER'` statt `\Ilch\Database\Mysql\Expression\Join::INNER`.

Bei den Join-Bedingungen ist Folgendes zu beachten: Werden zwei Felder miteinander verglichen, muss der Vergleich als einzelner String angegeben werden (siehe Integer-Schlüssel in den „Allgemeinen Grundlagen“). Normale Vergleiche der Form `Feld => Wert` können im selben Array angegeben werden:

```
// Kurze Variante
$select = $this->db()->select()
    ->fields(['u.name', 'group' => 'g.name'])
    ->from(['u' => 'User'])
    ->join(['g' => 'Group'], 'u.group_id = g.id');

// Zweite kurze Variante
$select = $this->db()->select()
    ->fields(['u.name'])
    ->from(['u' => 'User'])
    ->join(['g' => 'Group'], 'u.group_id = g.id', 'INNER', ['group' => 'g.name']);

// Lange Variante
$select = $this->db()->select()
    ->fields(['u.name'])
    ->from(['u' => 'User']);

$join = $select->createJoin(['g' => 'Group']);
$join->setFields(['group' => 'g.name'])
    ->setConditions(['u.group_id = g.id']);

$select->addJoin($join);
```

Diese Beispiele entsprechen folgender Abfrage:

~~~
SELECT `u`.`name`,`g`.`name` AS `group` FROM `[prefix]_User` AS `u` INNER JOIN `[prefix]_Group` AS `g` ON `u`.`group_id` = `g`.`id`;
~~~

Es können auch mehrere Joins und – sofern keine Felder miteinander verglichen werden – normale Vergleiche verwendet werden:

```
$select = $this->db()->select()
    ->fields(['u.name'])
    ->from(['u' => 'User'])
    ->join(['g' => 'Group'], 'u.group_id = g.id', 'INNER', ['group' => 'g.name'])
    ->join(['a' => 'Article'], ['u.id = a.user_id', 'a.category' => 'Test'], 'LEFT', ['articles' => 'COUNT(a.id)'])
    ->group(['u.name']);
```

Dieses Beispiel entspricht folgender Abfrage (zur besseren Lesbarkeit mit Zeilenumbrüchen):

~~~
SELECT `u`.`name`, `g`.`name` AS `group`, COUNT(a.id) AS `articles`
  FROM `[prefix]_User` AS `u`
  INNER JOIN `[prefix]_Group` AS `g` ON `u`.`group_id` = `g`.`id`
  LEFT JOIN `[prefix]_Article` AS `a` ON (`u`.`id` = `a`.`user_id` AND `a`.`category` = "Test")
  GROUP BY `u`.`name`;
~~~

Ein `CROSS JOIN` erzeugt das kartesische Produkt zweier Tabellen und hat keine `ON`-Bedingung:

```
// Kurze Variante
$select = $this->db()->select()
    ->fields(['u.name', 'g.name'])
    ->from(['u' => 'User'])
    ->join(['g' => 'Group'], [], 'CROSS');
```

Dieses Beispiel entspricht folgender Abfrage:

~~~
SELECT `u`.`name`,`g`.`name` FROM `[prefix]_User` AS `u` CROSS JOIN `[prefix]_Group` AS `g`;
~~~

Hinweis: Ein `CROSS JOIN` akzeptiert keine Bedingungen. Werden Bedingungen angegeben, wird eine Exception geworfen. Für den Join-Typ steht die Konstante `\Ilch\Database\Mysql\Expression\Join::CROSS` zur Verfügung.
