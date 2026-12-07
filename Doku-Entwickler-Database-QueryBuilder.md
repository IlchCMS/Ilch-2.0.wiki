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

Der typische Ablauf ist immer derselbe: Der QueryBuilder wird über eine der Methoden der Mysql-Klasse erzeugt, mit Methoden konfiguriert (Tabelle, Felder, Bedingungen, ...) und schließlich mit execute() ausgeführt. Select liefert dabei ein Result-Objekt zurück, Insert, Update und Delete geben die Anzahl der betroffenen Zeilen als int zurück (beim Einzel-Insert den neuen Primärkey).

Es wurde versucht die QueryBuilder zum einen intuitiv benutzbar, zum anderen aber auch einfach benutzbar zu machen, daher können Queries auf unterschiedliche Art und Weise erzeugt werden.

Bei folgenden Codebeispielen wird davon ausgegangen, dass man sich in einem Mapper befindet und $this->db() ein \Ilch\Database\Mysql Objekt ist. Für jeden QueryBuilder gibt es eine Kurzform und auch die Möglichkeit der Langform; die Methoden where (samt orWhere und andWhere) und execute sind bei jedem QueryBuilder verfügbar, auch wenn where bei Insert ignoriert wird (es wird keine WHERE-Klausel ausgegeben).

Die in den Beispielen verwendeten Tabellen müssen nicht existieren und sind lediglich zur Anschauung.

Zur Vereinfachung werden die Klassennamen auf dieser Seite abgekürzt und einfach von Delete, Insert, Select, Update und Mysql gesprochen, auch wenn diese im Ilch\Database\Mysql Namespace sind.

Methoden der Mysql-Klasse zum Erzeugen der QueryBuilder

- **insert**(string $into = null, array $values = null): Insert

- **delete**(string $from = null, array $where = null): Delete

- **update**(string|array $table = null, array $values = null, array $where = null): Update

- **select**(string|array $fields = null, string $table = null, array $where = null, array $orderBy = null, int|array $limit = null): Select

Hinweis: Die Kurzform von select() akzeptiert für die Tabelle nur einen String. Ein Tabellen-Array (z. B. ['u' => 'User']) wird seit v2.2.0 mit einem TypeError abgelehnt (vor v2.2.0 war es zwar möglich, aber nie dokumentiert). Tabellen-Aliase (z. B. from(['u' => 'User'])) und abgeleitete Tabellen sind daher immer in der Langform anzugeben.

### Gemeinsame Grundlagen: where-Bedingungen und Bausteine

Alle vier QueryBuilder erben von der gemeinsamen Basisklasse QueryBuilder. Die Methoden **where**(), **andWhere**() und **orWhere()** sowie die Bausteine **comp**(), **andX**(), **orX()** und **expr**() stehen daher bei jedem QueryBuilder zur Verfügung. Die where-Bedingung wird von Select, Update und Delete in der erzeugten Query verwendet; bei Insert kann sie zwar gesetzt, wird aber in der Query nicht ausgegeben. having() ist nur bei Select wirksam (bei Update und Delete wird dafür eine Exception geworfen).

**Die where-Syntax: 'Feld [Operator]' => Wert**

Jeder Eintrag des where-Arrays hat die Form `Key => Wert`:

- **Nur Feldname als Key** (z. B. 'name'): Vergleich mit `=`.
- **Feld plus Operator als Key** (z. B. 'age >='): Das Feld ist alles vor dem ersten Leerzeichen, der Operator alles danach. Auch Operatoren mit Leerzeichen funktionieren: NOT LIKE, IS NOT, NOT BETWEEN, NOT REGEXP.
- **Skalarer Wert** wird maskiert (escaped) und mit Anführungszeichen versehen.
- **Array-Wert** ergibt eine IN-Liste (bei `=`) beziehungsweise NOT IN (bei `!=` oder `<>`); bei BETWEEN bzw. NOT BETWEEN muss das Array genau zwei Skalare enthalten.
- **Select-Objekt als Wert** wird als Unterabfrage `(SELECT ...)` auf der rechten Seite ausgegeben; erlaubte Operatoren sind =, <>, !=, <, >, <=, >=, IN und NOT IN. Bei EXISTS bzw. NOT EXISTS wird keine linke Seite ausgegeben.
- **Integer-Key**: Der Wert ist dann ein String der Form `links operator rechts`, mit dem zwei Felder miteinander verglichen werden (typischerweise bei Join-Bedingungen). Beide Seiten werden als Bezeichner maskiert, Funktionsaufrufe (erkennbar an der Klammer) bleiben wie angegeben.

```
$conditions = [
    'name' => 'Hans',           // `name` = "Hans"
    'age >=' => 18,             // `age` >= "18"
    'id IN' => [1, 2, 3],       // `id` IN ("1", "2", "3")
    'level =' => $sub,          // `level` = (SELECT ...)
    'EXISTS' => $sub,           // EXISTS (SELECT ...)
    'a.level = b.level',         // `a`.`level` = `b`.`level` (Integer-Key)
];
```

**Die Bausteine: comp(), andX(), orX(), expr()**

- **comp**($fieldAndOperator, $value): Erzeugt eine einzelne Vergleichsbedingung (Comparison). Der erste Parameter ist das Feld, optional gefolgt vom Operator; der Wert ist ein Skalar, ein Array (IN-Liste bzw. BETWEEN) oder ein Select-Objekt (Unterabfrage).
- **andX**($bedingungen) bzw. **orX**($bedingungen): Erzeugt eine Gruppe von Bedingungen, die per AND bzw. OR verknüpft wird. Die Einträge dürfen alles sein, was auch in einem where-Array erlaubt ist (Key => Wert oder Bausteine).
- **expr**($content): Erzeugt einen Expression-Wert, der als rohes SQL übernommen wird (nicht maskiert) - für MySQL-Funktionen und Ausdrücke wie NOW(), counter + 1 oder COUNT(*) > 1.

Die Bausteine können in where()-Arrays, in andX()/orX()-Gruppen und (bei Select) in having()-Arrays verwendet werden. Verschachteln lassen sich Gruppen über andX()/orX(); ein where-Array darf selbst keine verschachtelten normalen Arrays enthalten:

```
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

Dieses Beispiel entspricht der Query:

~~~
SELECT * FROM `[prefix]_User` AS `u` WHERE (`u`.`age` > "18" AND (`u`.`level` > "5" OR `u`.`points` >= "100"));
~~~

**andWhere() und orWhere(): Bedingungen nachträglich hinzufügen**

where() ersetzt immer die bestehende where-Bedingung. andWhere() und orWhere() fügen Bedingungen hinzu. Wie das Zusammenspiel genau funktioniert, hängt davon ab, in welcher Form die bestehende where-Bedingung gesetzt wurde:

- Besteht die where-Bedingung bereits aus einer Gruppe (also einem Array oder andX()/orX()):
  - gleicher Verknüpfungsoperator: die neuen Bedingungen werden flach in die Gruppe aufgenommen,
  - gegensätzlicher Operator: die bestehende Gruppe wird als Teilgruppe der neuen Bedingung verpackt.
- Achtung: Ist die bestehende where-Bedingung ein einzelner Baustein (z. B. where($select->comp(...))), so wird sie von andWhere() bzw. orWhere() nicht ergänzt, sondern ersetzt. Wer andWhere()/orWhere() verwenden will, setzt die Bedingung daher zuerst als Array (z. B. where([$select->comp(...)])).

```
// Ausgangszustand: Array, also eine AND-Gruppe
$select->where(['u.age >' => 18]);

// Gleicher Operator: flach in die AND-Gruppe aufgenommen
$select->andWhere(['u.level >' => 5]);
// -> WHERE (`u`.`age` > "18" AND `u`.`level` > "5")

// Gegensätzlicher Operator: die bestehende (mehrteilige) Gruppe wird Teilgruppe
$select->where(['u.age >' => 18, 'u.level >' => 5]);
$select->orWhere(['u.points >' => 100]);
// -> WHERE ((`u`.`age` > "18" AND `u`.`level` > "5") OR `u`.`points` > "100")
```

### Transaktionen

Mehrere Queries können atomar in einer Transaktion ausgeführt werden. Die Transaktionsmethoden stehen direkt auf dem Mysql-Adapter.

Methoden:

- **beginTransaction**(): Mysql Startet eine Transaktion (innerhalb einer bestehenden Transaktion wird stattdessen ein Savepoint angelegt, dadurch sind verschachtelte Transaktionen möglich)

- **commit**(): Mysql Bestätigt die aktive Transaktion (bzw. den innersten Savepoint)

- **rollback**(): Mysql Bricht die aktive Transaktion ab (bzw. rollt bis zum innersten Savepoint zurück)

- **inTransaction**(): bool Gibt an, ob derzeit eine Transaktion (oder ein Savepoint) aktiv ist

- **transaction**(callable $callback): mixed Führt den Callback in einer Transaktion aus und gibt dessen Rückgabewert zurück

Codebeispiel:

```
//Kurzform (Callback)
$this->db()->transaction(function ($db) {
    $db->update('User', ['name' => 'Hans Wurst'], ['id' => 5])->execute();
    $db->insert('UserLog', ['event' => 'rename', 'user_id' => 5])->execute();
});

//Lange Form (manuell)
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

- Ein verschachtelter beginTransaction()-Aufruf legt einen Savepoint an, ein commit()/rollback()-Aufruf wirkt dann nur auf die innerste Ebene, die äußere Transaktion bleibt aktiv.
- Wirft der Callback von transaction() eine Exception, wird die Transaktion automatisch zurückgerollt und die ursprüngliche Exception weitergeworfen.
- Während der Callback von transaction() läuft, ist die Fehlerbehandlung temporär auf THROW_EXCEPTIONS umgeschaltet, sodass eine fehlerhafte Query nicht zu teilweise bestätigten Daten führen kann; der vorherige Modus wird danach wiederhergestellt.
- Achtung: DDL-Statements (CREATE, ALTER, DROP) führen in MySQL zu einem impliziten Commit.

### Insert

Fangen wir mit dem Einfachsten an: dem Einfügen von neuen Daten mittels dem Insert Query Builder. Der Insert Query Builder bietet neben execute() folgende Methoden:

- **into**(string $table): Insert

- **values**(array $values): Insert

- **columns**(array $columns): Insert

- **fromSelect**(Select|string $select): Insert

- **onDuplicateKeyUpdate**(array $updateValues): Insert

- **ignore**(): Insert

- **replace**(): Insert

- **execute**(): int gibt bei Einzel-Inserts den neuen Primärkey zurück, bei Mehrfach-Inserts die Anzahl betroffener Zeilen

Codebeispiel:

```
//Kurzform
$userId = $this->db()->insert('User', ['name' => 'Hans', 'email' => 'hans@mail.de'])->execute();

//Lange Form
$insert = $this->db()->insert();
$userId = $insert->into('User')
    ->values(['name' => 'Hans', 'email' => 'hans@mail.de'])
    ->execute();
```

Diese Beispiele entsprechen der Query

~~~
INSERT INTO `[prefix]_User` (`name`,`email`) VALUES ("Hans","hans@mail.de");
~~~

Es ist ebenfalls möglich, mehrere Zeilen mit einem Insert hinzuzufügen. Es können maximal 1000 Zeilen gleichzeitig hinzugefügt werden.

```
$this->db()->insert('User')
->columns(['name', 'email'])
->values([['Hans', 'hans@mail.de'], ['Peter', 'peter@mail.de'], ['Bob', 'bob@mail.de']])
->execute();
```

Bei Mehrfach-Inserts werden die Werte einer Zeile den Spalten in der Reihenfolge von columns() zugeordnet; ohne columns() kann nur eine einzelne Zeile über die Arraykeys von values() eingefügt werden.

#### INSERT IGNORE und REPLACE

Statt bei einem Unique-Key-Konflikt eine Datenbank-Fehlermeldung auszulösen, kann das Einfügen entschärft werden:

- **ignore**(): kollidierende Zeilen werden übersprungen (INSERT IGNORE)

- **replace**(): die kollidierende Zeile wird gelöscht und die neue Zeile eingefügt (REPLACE INTO)

```
//Kurzform
$this->db()->insert('User', ['name' => 'Hans', 'email' => 'hans@mail.de'])
    ->ignore()
    ->execute();

$this->db()->insert('User', ['name' => 'Hans', 'email' => 'hans@mail.de'])
    ->replace()
    ->execute();
```

Diese Beispiele entsprechen den Queries

~~~
INSERT IGNORE INTO `[prefix]_User` (`name`,`email`) VALUES ("Hans","hans@mail.de");
REPLACE INTO `[prefix]_User` (`name`,`email`) VALUES ("Hans","hans@mail.de");
~~~

#### Einfügen oder Aktualisieren (ON DUPLICATE KEY UPDATE)

Statt kollidierende Zeilen zu ignorieren, kann bei einem Unique-Key-Konflikt die vorhandene Zeile aktualisiert werden:

```
//Kurzform
$userId = $this->db()->insert('User', ['name' => 'Hans', 'email' => 'hans@mail.de'])
    ->onDuplicateKeyUpdate(['email' => 'hans@mail.de'])
    ->execute();

//Lange Form mit Expression-Werten (siehe unten)
$insert = $this->db()->insert('User', ['name' => 'Hans', 'counter' => 1]);
$insert->onDuplicateKeyUpdate([
    'name' => $insert->expr('VALUES(name)'),
    'counter' => $insert->expr('counter + 1'),
]);
$userId = $insert->execute();
```

Diese Beispiele entsprechen den Queries

~~~
INSERT INTO `[prefix]_User` (`name`,`email`) VALUES ("Hans","hans@mail.de") ON DUPLICATE KEY UPDATE `email` = "hans@mail.de";
INSERT INTO `[prefix]_User` (`name`,`counter`) VALUES ("Hans","1") ON DUPLICATE KEY UPDATE `name` = VALUES(name),`counter` = counter + 1;
~~~

Hinweise:

- Ein einfacher null-Wert in onDuplicateKeyUpdate() wird übersprungen, der vorhandene Wert bleibt dann erhalten.
- Die Kombination von replace() und onDuplicateKeyUpdate() ist kein gültiges SQL und wird mit einer Exception abgelehnt.
- Achtung: Liefert execute() bei einem Upsert die lastInsertId, ist das bei einer neuen Zeile der neue Primärkey, bei einer Aktualisierung einer vorhandenen Zeile aber nur der zuletzt auf der Verbindung erzeugte Wert (nicht die Id der aktualisierten Zeile). Wer die Id in beiden Fällen braucht, kann im Update-Wert z.B. 'id' => $insert->expr('LAST_INSERT_ID(id)') angeben.

#### Expression-Werte (rohes SQL)

Die Werte in values() (und in onDuplicateKeyUpdate()) dürfen neben Skalaren auch \Ilch\Database\Mysql\Expression\Expression-Objekte sein, die mit der expr() Methode des QueryBuilders erzeugt werden. Diese werden als rohes SQL in die Query übernommen und erlauben damit MySQL-Funktionen und Ausdrücke:

```
$insert = $this->db()->insert('User');
$insert->values([
    'name' => 'Hans',
    'created' => $insert->expr('NOW()'),
    'deleted' => $insert->expr('NULL'),
])->execute();
```

Dieses Beispiel entspricht der Query

~~~
INSERT INTO `[prefix]_User` (`name`,`created`,`deleted`) VALUES ("Hans",NOW(),NULL);
~~~

Hinweis: Ein einfacher null-Wert wird übersprungen, damit greift der Standardwert der Spalte; ein explizites NULL muss über expr('NULL') angegeben werden.

#### Einfügen aus SELECT (fromSelect)

Anstatt fester Werte können die einzufügenden Zeilen auch aus einer SELECT Query stammen. Übergibt man ein Select-Objekt, wird die erzeugte Query verwendet, ein String wird wie angegeben (rohes SQL) übernommen:

```
//Kurzform
$this->db()->insert('UserCopy')
    ->fromSelect($this->db()->select(null, 'User'))
    ->execute();

//Lange Form mit Spaltenbeschränkung
$insert = $this->db()->insert('UserCopy');
$insert->columns(['name', 'email'])
    ->fromSelect($this->db()->select(['name', 'email'], 'User'))
    ->execute();
```

Diese Beispiele entsprechen den Queries

~~~
INSERT INTO `[prefix]_UserCopy` SELECT * FROM `[prefix]_User`;
INSERT INTO `[prefix]_UserCopy` (`name`,`email`) SELECT `name`,`email` FROM `[prefix]_User`;
~~~

Hinweis: fromSelect() ist mit values() gegenseitig ausschließend und kann mit columns(), ignore(), replace() und onDuplicateKeyUpdate() kombiniert werden.

### Delete

Kommen wir zum nächsten, dem Löschen. Beim Löschen kann optional eine Bedingung angegeben werden, und meist will man nicht alle Daten einer Tabelle löschen! Dafür gibt es dann die where Methode.

Methoden:

- **from**(string $table): Delete

- **join**(string|array $table, string|array $conditions, string $type = Join::INNER): Delete

- **where**(array $where): Delete

- **limit**(int $limit): Delete

- **execute**(): int Anzahl gelöschter Zeilen

Codebeispiel:

```
//Kurzform
$deleted = $this->db()->delete('User', ['name' => 'Hans'])->execute();

//Lange Form
$delete = $this->db()->delete();
$deleted = $delete->from('User')
    ->where(['name' => 'Hans'])
    ->execute();
```

Diese Beispiele entsprechen der Query

~~~
DELETE FROM `[prefix]_User` WHERE `name` = "Hans";
~~~

#### Mehrtabellen-DELETE (Joins) und LIMIT

Gibt man einen Join an, wird die MySQL-Mehrtabellenform `DELETE <Tabelle> FROM <Tabelle> JOIN ...` erzeugt: Gelöscht werden die Zeilen der Tabelle aus from(), deren Join-Bedingung erfüllt ist. Die where Bedingung darf dabei auch die per Join verknüpfte Tabelle betreffen:

```
//Lange Form
$delete = $this->db()->delete();
$deleted = $delete->from('User')
    ->join('Group', 'User.group_id = Group.id')
    ->where(['Group.name' => 'Admins'])
    ->execute();
```

Dieses Beispiel entspricht der Query

~~~
DELETE `[prefix]_User` FROM `[prefix]_User` INNER JOIN `[prefix]_Group` ON `User`.`group_id` = `Group`.`id` WHERE `Group`.`name` = "Admins";
~~~

Zusätzlich kann die Anzahl der zu löschenden Zeilen mit limit() begrenzt werden:

```
$deleted = $this->db()->delete('User', ['name' => 'Hans'])
    ->limit(10)
    ->execute();
```

Dieses Beispiel entspricht der Query

~~~
DELETE FROM `[prefix]_User` WHERE `name` = "Hans" LIMIT 10;
~~~

Hinweis: limit() wird bei Mehrtabellen-DELETE (mit Joins) nicht unterstützt und wirft eine Exception.

### Update

Ohne lange Vorrede nun zum Update, hiermit hat man die Möglichkeit, Daten und Bedingungen anzugeben.

Methoden:

- **table**(string|array $table): Update, auch als Array mit Alias als Key möglich, damit die SET-Spalten mit dem Alias qualifiziert werden können

- **values**(array $values): Update

- **join**(string|array $table, string|array $conditions, string $type = Join::INNER): Update

- **where**(array $where): Update

- **orderBy**(array $order): Update

- **limit**(int $limit): Update

- **ignore**(): Update

- **execute**(): int Anzahl geänderter Zeilen

Codebeispiel:

```
//Kurzform
$updated = $this->db()->update('User', ['name' => 'Hans Wurst'], ['name' => 'Hans'])->execute();

//Lange Form
$update = $this->db()->update();
$updated = $update->table('User')
    ->values(['name' => 'Hans Wurst'])
    ->where(['name' => 'Hans'])
    ->execute();
```

Diese Beispiele entsprechen der Query

~~~
UPDATE `[prefix]_User` SET `name` = "Hans Wurst" WHERE `name` = "Hans";
~~~

Hinweis: Bei Select heißt die Sortierungsmethode order(), bei Update orderBy().

#### Expression-Werte (rohes SQL)

Wie beim Insert dürfen die Werte in values() auch \Ilch\Database\Mysql\Expression\Expression-Objekte (erzeugt mit expr()) sein, die als rohes SQL übernommen werden:

```
$update = $this->db()->update('User');
$update->values([
    'name' => 'Hans Wurst',
    'counter' => $update->expr('counter + 1'),
    'updated' => $update->expr('NOW()'),
])
->where(['name' => 'Hans'])
->execute();
```

Dieses Beispiel entspricht der Query

~~~
UPDATE `[prefix]_User` SET `name` = "Hans Wurst",`counter` = counter + 1,`updated` = NOW() WHERE `name` = "Hans";
~~~

Hinweis: Ein einfacher null-Wert wird wie bisher übersprungen, ein explizites NULL muss über expr('NULL') angegeben werden.

#### Mehrtabellen-UPDATE (Joins)

Gibt man einen Join an, wird die Mehrtabellenform erzeugt: Die Spaltennamen in values() (und in where) dürfen dabei mit dem Tabellennamen (oder Alias) qualifiziert werden:

```
$update = $this->db()->update()
    ->table('User')
    ->values(['User.name' => 'Hans Wurst'])
    ->join('Group', 'User.group_id = Group.id')
    ->where(['Group.name' => 'Admins'])
    ->execute();
```

Dieses Beispiel entspricht der Query

~~~
UPDATE `[prefix]_User` INNER JOIN `[prefix]_Group` ON `User`.`group_id` = `Group`.`id` SET `User`.`name` = "Hans Wurst" WHERE `Group`.`name` = "Admins";
~~~

#### Sortierung, Limit und UPDATE IGNORE

Eine UPDATE Query kann zusätzlich mit orderBy() sortiert und mit limit() auf eine bestimmte Anzahl an Zeilen begrenzt werden. Mit ignore() wird aus der Query ein UPDATE IGNORE, das Zeilen überspringt, die einen Unique-Constraint verletzen würden, statt eine Fehlermeldung auszulösen:

```
//Kurzform
$updated = $this->db()->update('User', ['points' => 10], ['level >' => 5])
    ->orderBy(['id' => 'ASC'])
    ->limit(5)
    ->execute();

//UPDATE IGNORE
$updated = $this->db()->update('User', ['name' => 'Hans'])
    ->ignore()
    ->execute();
```

Diese Beispiele entsprechen den Queries

~~~
UPDATE `[prefix]_User` SET `points` = "10" WHERE `level` > "5" ORDER BY `id` ASC LIMIT 5;
UPDATE IGNORE `[prefix]_User` SET `name` = "Hans";
~~~

### Select und Result

Kommen wir nun zum komplexesten QueryBuilder, dem Select. Es ist nun auch möglich, Queries mit Joins und Group By zu erzeugen. Als Ergebnis beim Ausführen der Query wird ein Result-Objekt zurückgeliefert, welches in diesem Kapitel auch etwas näher beleuchtet wird.

Methoden:

- **from**(string|array|Select $table): Select, ein Select-Objekt kann hier auch als abgeleitete Tabelle übergeben werden (als Array mit Alias, siehe Abgeleitete Tabellen)

- **fields**(string|array $fields, bool $replace = true): Select, mit $replace = false werden die Felder an die bestehende Feldliste angehängt

- **distinct**(bool $distinct = true): Select

- **where**(array|CompositePart $where, string $type = 'and'): Select, $where ist ein Array oder ein Baustein (comp/andX/orX, siehe Gemeinsame Grundlagen)

- **andWhere**(array|CompositePart $where): Select

- **orWhere**(array|CompositePart $where): Select

- **order**(array $order): Select

- **limit**(int|array $limit): Select

- **offset**(int $offset): Select

- **page**(int $page): Select

- **join**(string|array|Select $table, string|array $conditions, string $type = Join::INNER, array $fields = null): Select

- **createJoin**(string|array $table, string $type = Join::INNER): Join

- **addJoin**(Join $join): Select

- **group**(array $fields, bool $replace = true): Select

- **having**(array|CompositePart $having, string $type = 'and'): Select

- **useFoundRows**(bool $useFoundRows = true): Select

- **forUpdate**(): Select

- **forShare**(): Select

- **union**(Select $other, bool $all = false): Select

- **execute**(): Result Ergebnisobjekt

Ein erstes einfaches Beispiel:

```
//Kurzform
$result = $this->db()->select(['name', 'email'], 'User', ['id' => 5])
    ->execute();

//Lange Form
$select = $this->db()->select();
$result = $select->fields(['name', 'email'])
    ->from('User')
    ->where(['id' => 5])
    ->execute();
```

Diese Beispiele entsprechen der Query

~~~
SELECT `name`,`email` FROM `[prefix]_User` WHERE `id` = "5";
~~~

#### Result

Da man damit ja noch nicht so viel anfangen kann, kommen wir nun direkt zum Result-Objekt.

- **getMysqliResult**(): mysqli_result

- **fetchCell**(int|string $name = null): string|false|null Gibt den Inhalt der nächsten Zelle zurück, die Zeile wird dabei verbraucht

- **getField**(int|string $name = null): string|false|null Gibt den Inhalt eines Feldes der aktuellen Zeile zurück, ohne sie zu verbrauchen (der Zeiger bleibt stehen, sodass das nächste fetch dieselbe Zeile wieder liest; false, wenn das Feld nicht im Ergebnis ist, null, wenn keine Zeilen mehr übrig sind)

- **fetchArray**(int $type = Result::BOTH): array|null Gibt das nächste Array zurück (je nach $type, indiziert, assoziativ oder beides)

- **fetchRow**(): array|null Gibt ein indiziertes Array der nächsten Zeile zurück (numerische Keys)

- **fetchAssoc**(): array|null Gibt ein assoziatives Array der nächsten Zeile zurück (Spaltennamen als Keys)

- **fetchObject**(string $className = null): object|stdClass|null Gibt das Objekt der nächsten Zeile zurück

- **fetchRows**(string $keyField = null, int $type = Result::ASSOC): array[] Gibt alle Zeilen des Ergebnisses als Arrays in einem Array zurück (optional indiziert über $keyField)

- **fetchList**(string $field = null, string $keyField = null): string[] Gibt ein Array mit den Werten einer Spalte aller Zeilen zurück (optional indiziert über $keyField)

- **getNumRows**(): int Anzahl der Zeilen in dem Ergebnis

- **getFieldCount**(): int Anzahl der Spalten in dem Ergebnis

- **getFieldNames**(): string[] Die Spaltennamen des Ergebnisses

- **setCurrentRow**(int $position): bool Setzt die interne Position der aktuellen Zeile der Ergebnismenge

- **getFoundRows**(): int Gibt die Gesamtzahl der Zeilen zurück, die auf die where-Bedingung treffen (unabhängig von limit()), wenn Select::useFoundRows() gesetzt wurde - dafür wird bei execute() zusätzlich eine COUNT-Query ausgeführt. Bei einer GROUP BY-Gruppierung wird die Anzahl der Gruppen gezählt. Ohne useFoundRows() gibt die Methode 0 zurück

Am Beispiel der vorherigen Select Query nun einige Beispiele, weitere folgen später bei weiteren Select-Beispielen. Nehmen wir an, die Zeile hat die Werte:

- name -> 'Hans'

- email -> 'hans@mail.de'

Jede Zeile steht nur für sich alleine, da ein weiterer Aufruf einer Funktion zur nächsten Zeile des Ergebnisses springt, am Ende der Ergebnismenge wird null zurückgegeben.

```
//fetchCell
$name  = $result->fetchCell();                 // -> 'Hans'
$name  = $result->fetchCell(0);                // -> 'Hans'
$name  = $result->fetchCell('name');           // -> 'Hans'
$email = $result->fetchCell(1);                // -> 'hans@mail.de'
$email = $result->fetchCell('email');          // -> 'hans@mail.de'
$invalid = $result->fetchCell('gibtsnicht');   // -> false

//getField (verbraucht die Zeile nicht, der Zeiger bleibt auf der aktuellen Zeile stehen)
$name  = $result->getField();                  // -> 'Hans'
$name  = $result->getField('name');            // -> 'Hans' (gleiche Zeile)
$name  = $result->getField(0);                 // -> 'Hans' (gleiche Zeile)
$invalid = $result->getField('gibtsnicht');    // -> false

//fetchArray
$array = $result->fetchArray();                // -> [0 => 'Hans', 1 => 'hans@mail.de', 'name' => 'Hans', 'email' => 'hans@mail.de']

//fetchRow
$array = $result->fetchRow();                  // -> [0 => 'Hans', 1 => 'hans@mail.de']

//fetchAssoc
$array = $result->fetchAssoc();                // -> ['name' => 'Hans', 'email' => 'hans@mail.de']

//fetchObject
$array = $result->fetchObject();               // -> stdClass('name' => 'Hans', 'email' => 'hans@mail.de')

//fetchRows
$array = $result->fetchRows();                 // -> [0 => ['name' => 'Hans', 'email' => 'hans@mail.de']]
$array = $result->fetchRows('name');           // -> ['Hans' => ['name' => 'Hans', 'email' => 'hans@mail.de']]

//fetchList
$list  = $result->fetchList();                 // -> [0 => 'Hans']
$list  = $result->fetchList('name');           // -> [0 => 'Hans']
$list  = $result->fetchList('email');          // -> [0 => 'hans@mail.de']
$list  = $result->fetchList('name', 'email');  // -> ['hans@mail.de' => 'Hans']

//getNumRows
$count = $result->getNumRows();                // -> 1

//getFieldCount
$fields = $result->getFieldCount();            // -> 2

//getFieldNames
$names = $result->getFieldNames();             // -> ['name', 'email']
```

Kommen wir zurück zum Select Query Builder, und kommen wir zu etwas komplizierteren Queries.

#### Funktionen

Wenn man nicht nur Felder, sondern auch eine MySQL-Funktion wie z.B. COUNT oder SUM verwenden möchte, so ist dies möglich. Sofern in einem Feld ein ( gefunden wird, wird angenommen, dass es eine Funktion ist und keine Anführungszeichen gesetzt.

```
//Kurzform
$result = $this->db()->select('COUNT(*)', 'User')
    ->execute();

//Lange Form
$select = $this->db()->select();
$result = $select->fields('COUNT(*)')
    ->from('User')
    ->execute();
```

Diese Beispiele entsprechen der Query

~~~
SELECT COUNT(*) FROM `[prefix]_User`;
~~~

#### Verwendung von Aliasen

Es gibt Aliase für Tabellen und Felder, dabei ist die Verwendung die gleiche: als Arraykey kann man den Alias angeben. Es ist bei Feldnamen möglich, wie bei MySQL auf den Alias (oder auch den Tabellennamen) mit . zu qualifizieren, was so richtig sinnvoll allerdings erst mit Joins wird.

Hinweis: Die Kurzform von select() akzeptiert für die Tabelle nur einen String; Tabellen-Aliase werden in der Langform mit from(['alias' => 'Tabelle']) angegeben.

```
//Lange Form
$select = $this->db()->select();
$result = $select->fields(['userId' => 'u.id', 'userName' => 'u.name'])
    ->from(['u' => 'User'])
    ->execute();
```

Dieses Beispiel entspricht der Query

~~~
SELECT `u`.`id` AS `userId`,`u`.`name` AS `userName` FROM `[prefix]_User` AS `u`;
~~~

#### DISTINCT

Mit distinct() wird die Feldliste mit dem DISTINCT-Keyword versehen, sodass doppelte Zeilen zusammengefasst werden:

```
//Lange Form
$select = $this->db()->select()
    ->from('User')
    ->fields(['name'])
    ->distinct();
```

Dieses Beispiel entspricht der Query

~~~
SELECT DISTINCT `name` FROM `[prefix]_User`;
~~~

Auch mit der impliziten Feldliste (*) ist distinct() möglich:

```
$select = $this->db()->select()
    ->from('User')
    ->distinct();
```

Dieses Beispiel entspricht der Query

~~~
SELECT DISTINCT * FROM `[prefix]_User`;
~~~

Hinweis: distinct() darf nicht mit einer Feldliste kombiniert werden, die bereits DISTINCT enthält (z. B. fields('DISTINCT id, name')), da das Keyword sonst doppelt ausgegeben würde.

#### Kompliziertere Bedingungen - 1. andere Operatoren als =

Natürlich soll es auch mit dem QueryBuilder möglich sein, komplizierte Bedingungen zusammenzubauen. Diese sind im übrigen bei allen QueryBuildern verfügbar (siehe Gemeinsame Grundlagen). Es ist möglich, bei Operatoren im Key die Bedingung mit anzugeben. Mehrere Bedingungen werden per AND verknüpft.

```
//Lange Form
$select = $this->db()->select();
$result = $select->from(['u' => 'User'])
    ->where(['u.id >' => 5, 'u.id <=' => 10])
    ->execute();
```

Dieses Beispiel entspricht der Query

~~~
SELECT * FROM `[prefix]_User` AS `u` WHERE (`u`.`id` > "5" AND `u`.`id` <= "10");
~~~

Gültige Vergleichsoperatoren

| Operator | Bedeutung |
| --- | --- |
| = | gleich |
| \<= | kleiner oder gleich |
| \>= | größer oder gleich |
| \< | kleiner |
| \> | größer |
| != | ungleich |
| \<\> | ungleich |
| LIKE | Zeichenkettenvergleich |
| NOT LIKE | Zeichenkettenvergleich verneint |
| IS | ist NULL (der angegebene Wert wird ignoriert) |
| IS NOT | ist nicht NULL (der angegebene Wert wird ignoriert) |
| REGEXP | regulärer Ausdruck |
| NOT REGEXP | regulärer Ausdruck verneint |
| IN | Wert ist in der Liste (Array-Wert) oder in der Unterabfrage (Select-Wert) |
| NOT IN | Wert ist nicht in der Liste oder Unterabfrage |
| BETWEEN | Wert liegt zwischen zwei Werten (Array mit genau zwei Skalaren) |
| NOT BETWEEN | Wert liegt nicht zwischen zwei Werten |
| EXISTS | Unterabfrage (Select-Wert) liefert mindestens eine Zeile, wird ohne linke Seite ausgegeben |
| NOT EXISTS | Unterabfrage (Select-Wert) liefert keine Zeile, wird ohne linke Seite ausgegeben |

#### Kompliziertere Bedingungen - Oder Bedingung

Natürlich ist es auch möglich, Bedingungen mit ODER zu verknüpfen. Es gibt viele verschiedene Wege, dies zu bewerkstelligen.

```
//QB initialisieren
$select = $this->db()->select();
$select->from(['u' => 'User']);

//1. Variante - setzt Bedingungen neu (alte Bedingungen werden überschrieben)
$select->where(['u.id >' => 5, 'u.id <=' => -10], 'or');

//2. Variante - setzt angegebene Bedingungen als Oder zu den schon gesetzten Bedingungen (in diesem Fall keine)
$select->orWhere(['u.id >' => 5, 'u.id <=' => -10]);

//3. Variante - setzt Bedingungen neu (alte Bedingungen werden überschrieben)
$select->where([$select->orX(['u.id >' => 5, 'u.id <=' => -10])]);

//Ergebnis erzeugen
$result = $select->execute();
```

Diese Beispiele entsprechen der Query

~~~
SELECT * FROM `[prefix]_User` AS `u` WHERE (`u`.`id` > "5" OR `u`.`id` <= "-10");
~~~

#### Kompliziertere Bedingungen - Verschachtelte Bedingung mit AND und OR

Weiter können die Bedingungen beliebig verschachtelt werden, noch viel weiter, als in dem Beispiel gezeigt.

```
//QB initialisieren
$select = $this->db()->select();
$select->from(['u' => 'User']);

//1. Variante - nachträgliches Hinzufügen von weiteren Bedingungen !Achtung:! Reihenfolge der Aufrufe beachten
$select->where(['u.id >' => 5, 'u.id <=' => -10], 'or');
$select->andWhere(['u.age >' => 20]);

//2. Variante - komplett zusammenbauen und setzen
$select->where([$select->orX(['u.id >' => 5, 'u.id <=' => -10]), 'u.age >' => 20]);

//Ergebnis erzeugen
$result = $select->execute();
```

Diese Beispiele entsprechen der Query

~~~
SELECT * FROM `[prefix]_User` AS `u` WHERE ((`u`.`id` > "5" OR `u`.`id` <= "-10") AND `u`.`age` > "20");
~~~

#### Kompliziertere Bedingungen - Intervalle (BETWEEN / NOT BETWEEN)

Mit BETWEEN und NOT BETWEEN kann geprüft werden, ob ein Wert in einem Intervall liegt. Der Wert ist dabei ein Array mit genau zwei Skalaren, andernfalls wird eine Exception geworfen:

```
//Kurzform
$result = $this->db()->select(null, 'User', ['age BETWEEN' => [18, 65]])
    ->execute();

//Lange Form (auch als eigene Vergleichsbedingung über comp() bildbar)
$select = $this->db()->select();
$result = $select->from('User')
    ->where([$select->comp('age NOT BETWEEN', [18, 65])])
    ->execute();
```

Diese Beispiele entsprechen den Queries

~~~
SELECT * FROM `[prefix]_User` WHERE `age` BETWEEN "18" AND "65";
SELECT * FROM `[prefix]_User` WHERE `age` NOT BETWEEN "18" AND "65";
~~~

#### Kompliziertere Bedingungen - Reguläre Ausdrücke (REGEXP / NOT REGEXP)

Mit REGEXP und NOT REGEXP können Zeichenketten mit regulären Ausdrücken gefiltert werden, das Muster wird wie jeder andere Wert maskiert:

```
//Kurzform
$result = $this->db()->select(null, 'User', ['name REGEXP' => '^h.*$'])
    ->execute();
```

Dieses Beispiel entspricht der Query

~~~
SELECT * FROM `[prefix]_User` WHERE `name` REGEXP "^h.*$";
~~~

#### Kompliziertere Bedingungen - Unterabfragen (IN, EXISTS, NOT EXISTS)

Als Wert einer Bedingung darf auch ein Select-Objekt angegeben werden, es wird dann als Unterabfrage in der Form `(SELECT ...)` auf der rechten Seite der Bedingung ausgegeben:

```
//IN mit Unterabfrage
$sub = $this->db()->select('id', 'Group')
    ->where(['name' => 'Admins']);

$result = $this->db()->select(null, 'User', ['group_id IN' => $sub])
    ->execute();

//EXISTS mit korrelierter Unterabfrage
$exists = $this->db()->select('Group.id', 'Group')
    ->where(['Group.id = User.id']);

$result = $this->db()->select(null, 'User', ['EXISTS' => $exists])
    ->execute();

//NOT EXISTS
$result = $this->db()->select(null, 'User', ['NOT EXISTS' => $exists])
    ->execute();
```

Diese Beispiele entsprechen den Queries

~~~
SELECT * FROM `[prefix]_User` WHERE `group_id` IN (SELECT `id` FROM `[prefix]_Group` WHERE `name` = "Admins");
SELECT * FROM `[prefix]_User` WHERE EXISTS (SELECT `Group`.`id` FROM `[prefix]_Group` WHERE `Group`.`id` = `User`.`id`);
SELECT * FROM `[prefix]_User` WHERE NOT EXISTS (SELECT `Group`.`id` FROM `[prefix]_Group` WHERE `Group`.`id` = `User`.`id`);
~~~

Hinweise:

- Für EXISTS und NOT EXISTS wird keine linke Seite ausgegeben, der Key der Bedingung ist nur der Operator.
- Als Vergleichsoperatoren mit einer Unterabfrage sind =, <>, !=, <, >, <=, >=, IN und NOT IN möglich; bei = und den anderen Einzelvergleichen muss die Unterabfrage genau eine Zeile liefern.
- Arrays als Wert erzeugen eine IN-Liste, z. B. where(['id' => [1, 2, 3]]) ergibt `id` IN ("1", "2", "3"); mit einem Ungleich-Operator (!= oder <>) wird daraus NOT IN.

#### Sortierung

```
//Kurzform (direkt bei Aufruf von select())
$select = $this->db()->select(null, 'User', null, ['name' => 'DESC']);

//Lange Variante
$select = $this->db()->select()
    ->from('User')
    ->order(['name' => 'DESC']);
```

Diese Beispiele entsprechen der Query

~~~
SELECT * FROM `[prefix]_User` ORDER BY `name` DESC;
~~~

Natürlich können mehrere Sortierungen angegeben werden.

#### Verwendung von Limit (ggf. mit offset und page)

Kommen wir wieder zur Auswahl von Bereichen mit Limit und co.

```
//Kurzform (direkt bei Aufruf von select())
$select = $this->db()->select(null, 'User', null, null, 5);

//Lange Variante
$select = $this->db()->select()
    ->from('User')
    ->limit(5);
```

Diese Beispiele entsprechen der Query

~~~
SELECT * FROM `[prefix]_User` LIMIT 5;
~~~

Natürlich kann man auch einen bestimmten Bereich auswählen, dafür gibt es mehrere Möglichkeiten.

```
//Kurzform (direkt bei Aufruf von select())
$select = $this->db()->select(null, 'User', null, null, [20, 10]);

//Lange Variante - nur limit (Offset von 20 und Limit von 10)
$select = $this->db()->select()
    ->from('User')
    ->limit([20, 10]);

//Lange Variante - mit limit und offset
$select = $this->db()->select()
->from('User')
->limit(10)
->offset(20);

//Lange Variante - mit limit und page
$select = $this->db()->select()
->from('User')
->limit(10)
->page(3);
```

Diese Beispiele entsprechen der Query

~~~
SELECT * FROM `[prefix]_User` LIMIT 20, 10;
~~~

Hinweise:

- limit() als Array [20, 10] bedeutet Offset 20 und Limit 10, also das identische SQL wie limit(10) mit offset(20) oder page(3).
- page($n) berechnet das Offset als (n − 1) × limit: page(3) bei limit(10) liefert also LIMIT 20, 10 (die dritte Seite mit je 10 Zeilen).
- Wenn offset() und page() gleichzeitig gesetzt sind, gewinnt offset(), page() wird dann ignoriert.
- Achtung: page() ohne limit() ist ein stilles Nichts - es wird gar keine LIMIT-Klausel ausgegeben, die Query liefert alle Zeilen. page() ist nur mit limit() sinnvoll.
- offset() ohne limit() ergibt dagegen LIMIT <offset>, 99999999, also alle Zeilen ab dem Offset.

#### Gruppierung (GROUP BY)

Die Gruppierung ist nur als lange Variante verfügbar, wobei der QueryBuilder natürlich auch über select() vorkonfiguriert werden kann. Man kann die Felder wie bei fields() angeben; mit dem optionalen zweiten Parameter $replace = false werden die Felder an die bestehende Gruppenliste angehängt statt sie zu ersetzen.

```
//Lange Variante
$select = $this->db()->select()
    ->from('User')
    ->group(['name']);
```

Dieses Beispiel entspricht der Query

~~~
SELECT * FROM `[prefix]_User` GROUP BY `name`;
~~~

Es ist ebenfalls möglich Funktionen wie MONTH() oder MAX() zu nutzen. Sofern in einem Feld ein Funktionsaufruf gefunden wird, werden keine Anführungszeichen gesetzt.

#### HAVING

Nach einer Gruppierung können die Gruppen mit having() gefiltert werden. Im Gegensatz zu where(), das auf den Zeilen vor der Gruppierung arbeitet, wird having() auf den gruppierten Werten geprüft:

```
//Lange Form
$select = $this->db()->select()
    ->from('Article')
    ->group(['category'])
    ->having($select->expr('COUNT(*) > 1'));
```

Dieses Beispiel entspricht der Query

~~~
SELECT * FROM `[prefix]_Article` GROUP BY `category` HAVING COUNT(*) > 1;
~~~

Mehrere Bedingungen können als Array angegeben werden und werden per and (bzw. or) verknüpft, einzelne Bedingungen lassen sich über comp() bilden; analog zu andWhere()/orWhere() stehen orHaving() und andHaving() zum nachträglichen Hinzufügen zur Verfügung:

```
$select->having([
    $select->expr('COUNT(*) > 1'),
    $select->comp('SUM(`amount`) >', 100),
]);
```

Dieses Beispiel entspricht der Query

~~~
SELECT * FROM `[prefix]_Article` GROUP BY `category` HAVING (COUNT(*) > 1 AND SUM(`amount`) > "100");
~~~

Hinweise:

- having() ist nur für SELECT Queries gültig, bei Update und Delete wird eine Exception geworfen.
- Die HAVING-Klausel wird nach WHERE und GROUP BY, aber vor ORDER BY und LIMIT, ausgegeben.
- expr() erzeugt einen Expression-Wert, der als rohes SQL übernommen wird (siehe Expression-Werte).
- orHaving() und andHaving() verhalten sich wie orWhere() bzw. andWhere(): werden sie auf eine having-Bedingung angewendet, die kein Array (sondern z. B. eine einzelne expr()-Bedingung) ist, ersetzen sie diese statt sie zu ergänzen.

#### UNION

Mehrere Select Queries können per union() zu einer UNION zusammengefasst werden. Der Select, auf dem union() aufgerufen wird, ist der erste Operand, weitere Operanden werden in der Reihenfolge der Aufrufe angehängt:

```
//Lange Form
$select = $this->db()->select('name', 'User');
$other = $this->db()->select('name', 'Guest');

$result = $select->union($other)->execute();        // UNION, doppelte Zeilen werden zusammengefasst
$result = $select->union($other, true)->execute();  // UNION ALL, alle Zeilen
```

Diese Beispiele entsprechen den Queries

~~~
((SELECT `name` FROM `[prefix]_User`)) UNION ((SELECT `name` FROM `[prefix]_Guest`));
((SELECT `name` FROM `[prefix]_User`)) UNION ALL ((SELECT `name` FROM `[prefix]_Guest`));
~~~

Hinweise:

- Jeder Operand wird in Klammern ausgegeben; eigene ORDER BY- und LIMIT-Klauseln eines Operanden bleiben innerhalb seiner Klammern, die ORDER BY- und LIMIT-Klauseln des Selects, auf dem union() aufgerufen wurde, werden erst nach dem letzten Operanden angewendet.
- Auch die Zeilsperren-Klausel eines Operanden (forUpdate()/forShare()) bleibt innerhalb dessen Klammern; eine Sperren-Klausel am Ende einer UNION wäre ungültiges SQL.
- Die Anzahl der Spalten muss über alle Operanden übereinstimmen, dies wird von der Datenbank zur Laufzeit geprüft.

#### Zeilsperren (FOR UPDATE / LOCK IN SHARE MODE)

Innerhalb einer Transaktion (siehe Transaktionen) können die ausgewählten Zeilen gesperrt werden:

```
//exklusive Sperre
$select = $this->db()->select()
    ->from('User')
    ->where(['id' => 5])
    ->forUpdate();

//Sperre zum Lesen
$select = $this->db()->select()
    ->from('User')
    ->where(['id' => 5])
    ->forShare();
```

Diese Beispiele entsprechen den Queries

~~~
SELECT * FROM `[prefix]_User` WHERE `id` = "5" FOR UPDATE;
SELECT * FROM `[prefix]_User` WHERE `id` = "5" LOCK IN SHARE MODE;
~~~

Hinweise:

- Die Sperre gilt bis zum commit/rollback der umgebenden Transaktion.
- Bei InnoDB werden auch die Zeilen der per Join verknüpften Tabellen gesperrt.
- forUpdate() und forShare() sind sich gegenseitig ausschließend, wird das andere bereits gesetzt, wird eine Exception geworfen.
- "LOCK IN SHARE MODE" wird statt "FOR SHARE" ausgegeben, da letzteres erst ab MySQL 8.0 / MariaDB 10.9 existiert.
- Die Klausel wird nach ORDER BY, LIMIT und offset ausgegeben.

#### Abgeleitete Tabellen (SELECT als FROM- oder JOIN-Quelle)

from() und join() akzeptieren auch Select-Objekte, die als abgeleitete Tabellen (Inline-Views) ausgegeben werden. Ein Select muss dazu immer als Array mit einem Alias angegeben werden, da MySQL für abgeleitete Tabellen einen Alias verlangt. Ein Select ohne (String-)Alias wird mit einer Exception abgelehnt:

```
//als FROM-Quelle
$inner = $this->db()->select(['id', 'counter'], 'Source');

$select = $this->db()->select()
    ->from(['sub' => $inner])
    ->where(['sub.counter >' => 5]);

//als JOIN-Ziel
$inner = $this->db()->select(['id', 'name'], 'Source');

$select = $this->db()->select()
    ->from(['u' => 'User'])
    ->join(['sub' => $inner], 'u.id = sub.id');
```

Diese Beispiele entsprechen den Queries

~~~
SELECT * FROM (SELECT `id`,`counter` FROM `[prefix]_Source`) AS `sub` WHERE `sub`.`counter` > "5";
SELECT * FROM `[prefix]_User` AS `u` INNER JOIN (SELECT `id`,`name` FROM `[prefix]_Source`) AS `sub` ON `u`.`id` = `sub`.`id`;
~~~

Hinweis: Bedingungsfelder dürfen den Alias der abgeleiteten Tabelle verwenden.

#### Joins

Kommen wir am Ende noch zu Joins, dem wohl schwierigsten Thema. An dieser Stelle noch der Hinweis: Für die Join-Typen sollten die Konstanten der Join-Klasse verwendet werden. Um das Beispiel kürzer zu halten, habe ich direkt die String-Repräsentationen ('INNER' statt \Ilch\Database\Mysql\Expression\Join::INNER) verwendet.

Bei der Angabe der Bedingungen für die Joins ist zu beachten: Vergleicht man zwei Felder miteinander, so ist der Vergleich als ein einzelner String anzugeben (der Integer-Key aus den Gemeinsamen Grundlagen). Normale 'Feld => Wert'-Vergleiche dürfen im selben Array kombiniert werden:

```
//Kurze Variante
$select = $this->db()->select()
    ->fields(['u.name', 'group' => 'g.name'])
    ->from(['u' => 'User'])
    ->join(['g' => 'Group'], 'u.group_id = g.id');

//2. Kurze Variante
$select = $this->db()->select()
    ->fields(['u.name'])
    ->from(['u' => 'User'])
    ->join(['g' => 'Group'], 'u.group_id = g.id', 'INNER', ['group' => 'g.name']);

//Lange Variante
$select = $this->db()->select()
    ->fields(['u.name'])
    ->from(['u' => 'User']);

$join = $select->createJoin(['g' => 'Group']);
$join->setFields(['group' => 'g.name'])
    ->setConditions(['u.group_id = g.id']);

$select->addJoin($join);
```

Diese Beispiele entsprechen der Query

~~~
SELECT `u`.`name`,`g`.`name` AS `group` FROM `[prefix]_User` AS `u` INNER JOIN `[prefix]_Group` AS `g` ON `u`.`group_id` = `g`.`id`;
~~~

Es ist natürlich möglich, mehrere Joins auf einmal zu verwenden, und auch normale Vergleiche zu verwenden, wenn man nicht Felder miteinander vergleicht.

```
$select = $this->db()->select()
    ->fields(['u.name'])
    ->from(['u' => 'User'])
    ->join(['g' => 'Group'], 'u.group_id = g.id', 'INNER', ['group' => 'g.name'])
    ->join(['a' => 'Article'], ['u.id = a.user_id', 'a.category' => 'Test'], 'LEFT', ['articles' => 'COUNT(a.id)'])
    ->group(['u.name']);
```

Dieses Beispiel entspricht der Query (zur besseren Lesbarkeit Umbrüche eingefügt)

~~~
SELECT `u`.`name`, `g`.`name` AS `group`, COUNT(a.id) AS `articles`
  FROM `[prefix]_User` AS `u`
  INNER JOIN `[prefix]_Group` AS `g` ON `u`.`group_id` = `g`.`id`
  LEFT JOIN `[prefix]_Article` AS `a` ON (`u`.`id` = `a`.`user_id` AND `a`.`category` = "Test")
  GROUP BY `u`.`name`;
~~~

Ein CROSS JOIN erzeugt das kartesische Produkt zweier Tabellen und hat keine ON-Bedingung:

```
//Kurze Variante
$select = $this->db()->select()
    ->fields(['u.name', 'g.name'])
    ->from(['u' => 'User'])
    ->join(['g' => 'Group'], [], 'CROSS');
```

Dieses Beispiel entspricht der Query

~~~
SELECT `u`.`name`,`g`.`name` FROM `[prefix]_User` AS `u` CROSS JOIN `[prefix]_Group` AS `g`;
~~~

Hinweis: Ein CROSS JOIN akzeptiert keine Bedingungen, bei Angabe wird eine Exception geworfen. Für den Join-Typ ist die Konstante \Ilch\Database\Mysql\Expression\Join::CROSS verfügbar.
