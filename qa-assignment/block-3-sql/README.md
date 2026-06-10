# Блок 3: Анализ данных (SQL)

## Ход решения

Диалект: PostgreSQL. Все задачи решены с учётом edge cases (пустые таблицы, NULL-значения).

---

## Задача 1: Вторая по величине уникальная зарплата

**Таблица:** `Employee (id INT PRIMARY KEY, salary INT)`

**Требование:** Вернуть вторую по величине уникальную зарплату. Если её нет — вернуть `NULL`.

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

**Альтернатива через LIMIT/OFFSET (более явная):**

```sql
SELECT DISTINCT salary AS SecondHighestSalary
FROM Employee
ORDER BY salary DESC
LIMIT 1 OFFSET 1
UNION ALL
SELECT NULL
LIMIT 1;
```

> Если первый SELECT не вернул строк (нет второй уникальной зарплаты), `UNION ALL SELECT NULL` + `LIMIT 1` гарантирует возврат `NULL`.

**Пояснение:**

- `WHERE salary < (SELECT MAX(salary))` — исключает максимальную зарплату, затем берёт максимум из оставшихся.
- Ключевое слово `MAX` гарантирует возврат `NULL` если после фильтрации таблица пуста (например, все сотрудники имеют одинаковую зарплату).
- `DISTINCT` в альтернативном варианте гарантирует уникальность — если несколько сотрудников с одинаковой зарплатой.

**Edge cases:**
- Таблица пуста → возвращается `NULL` ✓
- Все зарплаты одинаковые → возвращается `NULL` ✓
- Только один уникальный размер зарплаты → возвращается `NULL` ✓

---

## Задача 2: Поиск дублирующихся email

**Таблица:** `Person (id INT PRIMARY KEY, email VARCHAR)`

**Требование:** Найти все email, которые встречаются более одного раза.

```sql
SELECT email
FROM Person
GROUP BY email
HAVING COUNT(*) > 1;
```

**Пояснение:**

- `GROUP BY email` — группирует строки по значению email.
- `HAVING COUNT(*) > 1` — оставляет только группы, где более одной записи, то есть дубликаты.
- В отличие от `WHERE`, `HAVING` применяется после агрегации.

**Edge cases:**
- Три записи с одинаковым email → email появляется в результате один раз (не трижды) ✓
- Все email уникальны → возвращается пустой набор ✓
- `NULL` в поле email → `GROUP BY` сгруппирует все `NULL` в одну группу (поведение PostgreSQL) ⚠️ — если нужно исключить NULL: добавить `WHERE email IS NOT NULL`

---

## Задача 3: Клиенты без заказов

**Таблицы:**
- `Customers (id INT PRIMARY KEY, name VARCHAR)`
- `Orders (id INT PRIMARY KEY, customerId INT FOREIGN KEY)`

**Требование:** Вернуть всех клиентов, которые ни разу не делали заказов.

```sql
SELECT name
FROM Customers
WHERE id NOT IN (
    SELECT customerId
    FROM Orders
    WHERE customerId IS NOT NULL
);
```

**Альтернатива через LEFT JOIN (предпочтительно по производительности):**

```sql
SELECT c.name
FROM Customers c
LEFT JOIN Orders o ON c.id = o.customerId
WHERE o.id IS NULL;
```

**Пояснение:**

- `LEFT JOIN` включает всех клиентов. Там, где нет совпадения с `Orders`, поля заказа будут `NULL`.
- `WHERE o.id IS NULL` — фильтрует только тех клиентов, у которых нет ни одного заказа.
- Предпочтительнее `NOT IN`, потому что `NOT IN` с подзапросом может вести себя непредсказуемо при наличии `NULL` в подзапросе (вся выборка возвращает пустой результат).

**Edge cases:**
- `Orders.customerId` содержит `NULL` → `NOT IN (NULL, ...)` вернёт пустой результат. В альтернативе `LEFT JOIN` этой проблемы нет ✓
- Клиент сделал 0 заказов → появляется в результате ✓
- Клиент сделал 1 и более заказов → не появляется в результате ✓
