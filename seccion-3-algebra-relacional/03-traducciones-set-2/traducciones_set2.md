# 1. SQL → Álgebra Relacional

## 1.1 Colores de los botes reservados por Albert

### SQL dado

```sql
SELECT DISTINCT b.color
FROM sailors s
JOIN reserves r ON r.sid = s.sid
JOIN boats    b ON b.bid = r.bid
WHERE s.sname = 'Albert';
```

### Álgebra Relacional

```text
π_{color}
(
  σ_{sname = 'Albert'}
  (
    sailors ⋈_{sailors.sid = reserves.sid} reserves
            ⋈_{reserves.bid = boats.bid} boats
  )
)
```

---

## 1.2 SID de marineros con rating ≥ 8 o que reservaron el bote 103

### SQL dado

```sql
SELECT sid FROM sailors WHERE rating >= 8
UNION
SELECT sid FROM reserves WHERE bid = 103;
```

### Álgebra Relacional

```text
π_{sid}(σ_{rating ≥ 8}(sailors))
∪
π_{sid}(σ_{bid = 103}(reserves))
```

---

## 1.3 Nombres de marineros que no reservaron un bote rojo

### SQL dado

```sql
SELECT s.sname
FROM sailors s
WHERE s.sid NOT IN (
  SELECT r.sid FROM reserves r JOIN boats b ON b.bid = r.bid
  WHERE b.color = 'red'
);
```

### Álgebra Relacional

```text
π_{sname}(sailors)
−
π_{sname}
(
  sailors ⋈_{sailors.sid = reserves.sid} reserves
          ⋈_{reserves.bid = boats.bid}
  σ_{color = 'red'}(boats)
)
```

---

## 1.4 SID de marineros con edad > 20 que no reservaron un bote rojo

### SQL dado

```sql
SELECT s.sid
FROM sailors s
WHERE s.age > 20
  AND s.sid NOT IN (
    SELECT r.sid FROM reserves r JOIN boats b ON b.bid = r.bid
    WHERE b.color = 'red'
  );
```

### Álgebra Relacional

```text
π_{sid}(σ_{age > 20}(sailors))
−
π_{sid}
(
  σ_{age > 20}(sailors)
  ⋈_{sailors.sid = reserves.sid} reserves
  ⋈_{reserves.bid = boats.bid}
  σ_{color = 'red'}(boats)
)
```

---

## 1.5 Nombres de marineros que reservaron al menos dos botes distintos

### SQL dado

```sql
SELECT DISTINCT s.sname
FROM sailors s
JOIN reserves r1 ON r1.sid = s.sid
JOIN reserves r2 ON r2.sid = s.sid
WHERE r1.bid <> r2.bid;
```

### Álgebra Relacional

```text
π_{sname}
(
  sailors ⋈_{sailors.sid = R1.sid}
  σ_{R1.sid = R2.sid ∧ R1.bid ≠ R2.bid}
  (
    ρ_{R1}(reserves) × ρ_{R2}(reserves)
  )
)
```

---

## 1.6 Nombres de marineros que reservaron todos los botes

### SQL dado

```sql
SELECT s.sname
FROM sailors s
WHERE NOT EXISTS (
  SELECT 1 FROM boats b
  WHERE NOT EXISTS (
    SELECT 1 FROM reserves r WHERE r.sid = s.sid AND r.bid = b.bid
  )
);
```

### Álgebra Relacional

```text
π_{sname}
(
  sailors ⋈
  (
    π_{sid,bid}(reserves) ÷ π_{bid}(boats)
  )
)
```

---

## 1.7 Nombres de marineros que reservaron todos los botes llamados BigBoat

### SQL dado

```sql
SELECT s.sname
FROM sailors s
WHERE NOT EXISTS (
  SELECT 1 FROM boats b
  WHERE b.bname = 'BigBoat'
    AND NOT EXISTS (
      SELECT 1 FROM reserves r WHERE r.sid = s.sid AND r.bid = b.bid
    )
);
```

### Álgebra Relacional

```text
π_{sname}
(
  sailors ⋈
  (
    π_{sid,bid}(reserves)
    ÷
    π_{bid}(σ_{bname = 'BigBoat'}(boats))
  )
)
```

---

## 1.8 Nombres de proveedores que suministran alguna parte roja

### SQL dado

```sql
SELECT DISTINCT s.sname
FROM suppliers s
JOIN catalog c ON c.sid = s.sid
JOIN parts   p ON p.pid = c.pid
WHERE p.color = 'red';
```

### Álgebra Relacional

```text
π_{sname}
(
  suppliers ⋈_{suppliers.sid = catalog.sid} catalog
            ⋈_{catalog.pid = parts.pid}
  σ_{color = 'red'}(parts)
)
```

---

## 1.9 SID de proveedores que suministran alguna parte roja o verde

### SQL dado

```sql
SELECT DISTINCT c.sid
FROM catalog c JOIN parts p ON p.pid = c.pid
WHERE p.color IN ('red','green');
```

### Álgebra Relacional

```text
π_{sid}
(
  catalog ⋈_{catalog.pid = parts.pid}
  σ_{color = 'red' ∨ color = 'green'}(parts)
)
```

---

## 1.10 SID de proveedores que suministran una parte roja o están en 21 George Street

### SQL dado

```sql
SELECT c.sid FROM catalog c JOIN parts p ON p.pid=c.pid WHERE p.color='red'
UNION
SELECT sid FROM suppliers WHERE address = '21 George Street';
```

### Álgebra Relacional

```text
π_{sid}
(
  catalog ⋈_{catalog.pid = parts.pid}
  σ_{color = 'red'}(parts)
)
∪
π_{sid}
(
  σ_{address = '21 George Street'}(suppliers)
)
```

---

## 1.11 SID de proveedores que suministran alguna parte roja y alguna verde

### SQL dado

```sql
SELECT sid FROM catalog c JOIN parts p ON p.pid=c.pid WHERE p.color='red'
INTERSECT
SELECT sid FROM catalog c JOIN parts p ON p.pid=c.pid WHERE p.color='green';
```

### Álgebra Relacional

```text
π_{sid}
(
  catalog ⋈_{catalog.pid = parts.pid}
  σ_{color = 'red'}(parts)
)
∩
π_{sid}
(
  catalog ⋈_{catalog.pid = parts.pid}
  σ_{color = 'green'}(parts)
)
```

---

## 1.12 Pares de SID tales que el primero cobra más que el segundo por la misma parte

### SQL dado

```sql
SELECT c1.sid AS sid_caro, c2.sid AS sid_barato
FROM catalog c1
JOIN catalog c2 ON c1.pid = c2.pid AND c1.cost > c2.cost;
```

### Álgebra Relacional

```text
π_{C1.sid, C2.sid}
(
  σ_{C1.pid = C2.pid ∧ C1.cost > C2.cost}
  (
    ρ_{C1}(catalog) × ρ_{C2}(catalog)
  )
)
```

---

## 1.13 SID de proveedores que suministran solo partes rojas

### SQL dado

```sql
SELECT sid FROM suppliers
EXCEPT
SELECT c.sid FROM catalog c JOIN parts p ON p.pid=c.pid WHERE p.color <> 'red';
```

### Álgebra Relacional

```text
π_{sid}(suppliers)
−
π_{sid}
(
  catalog ⋈_{catalog.pid = parts.pid}
  σ_{color <> 'red'}(parts)
)
```

---

## 1.14 SID de proveedores que suministran todas las partes

### SQL dado

```sql
SELECT c.sid
FROM catalog c
GROUP BY c.sid
HAVING COUNT(DISTINCT c.pid) = (SELECT COUNT(*) FROM parts);
```

### Álgebra Relacional

```text
π_{sid,pid}(catalog) ÷ π_{pid}(parts)
```

---

## 1.15 Nombres y salarios de jefes que tienen algún empleado con salario > 100

### SQL dado

```sql
SELECT DISTINCT b.name, b.salary
FROM employees b
JOIN supervises sv ON sv.boss = b.number
JOIN employees  e  ON e.number = sv.employee
WHERE e.salary > 100;
```

### Álgebra Relacional

```text
π_{B.name, B.salary}
(
  ρ_{B}(employees)
  ⋈_{B.number = supervises.boss} supervises
  ⋈_{supervises.employee = E.number}
  σ_{E.salary > 100}(ρ_{E}(employees))
)
```

---

## 1.16 Pares (jefe, empleado) donde el empleado gana más que su jefe

### SQL dado

```sql
SELECT b.name AS jefe, e.name AS empleado
FROM supervises sv
JOIN employees b ON b.number = sv.boss
JOIN employees e ON e.number = sv.employee
WHERE e.salary > b.salary;
```

### Álgebra Relacional

```text
π_{B.name, E.name}
(
  σ_{E.salary > B.salary}
  (
    ρ_{B}(employees)
    ⋈_{B.number = supervises.boss} supervises
    ⋈_{supervises.employee = E.number}
    ρ_{E}(employees)
  )
)
```

---

## 1.17 Nombres de empleados que no tienen jefe

### SQL dado

```sql
SELECT name FROM employees
WHERE number NOT IN (SELECT employee FROM supervises);
```

### Álgebra Relacional

```text
π_{name}(employees)
−
π_{name}
(
  employees ⋈_{employees.number = supervises.employee} supervises
)
```

---

## 1.18 Hora de cita y nombre del cliente para las citas de Giuliano el 2026-02-14

### SQL dado

```sql
SELECT c.name, a.atime
FROM appointments a
JOIN staff   s ON s.sid = a.sid
JOIN clients c ON c.cid = a.cid
WHERE a.adate = DATE '2026-02-14' AND s.name = 'Giuliano';
```

### Álgebra Relacional

```text
π_{clients.name, appointments.atime}
(
  σ_{adate = '2026-02-14' ∧ staff.name = 'Giuliano'}
  (
    appointments ⋈_{appointments.sid = staff.sid} staff
                 ⋈_{appointments.cid = clients.cid} clients
  )
)
```

---

## 1.19 Servicios que han sido solicitados al menos una vez

### SQL dado

```sql
SELECT DISTINCT service FROM appointments;
```

### Álgebra Relacional

```text
π_{service}(appointments)
```

---

## 1.20 Clientes que nunca tomaron el servicio manicure

### SQL dado

```sql
SELECT c.name, c.phone
FROM clients c
WHERE c.cid NOT IN (SELECT cid FROM appointments WHERE service = 'manicure');
```

### Álgebra Relacional

```text
π_{name, phone}(clients)
−
π_{name, phone}
(
  clients ⋈_{clients.cid = appointments.cid}
  σ_{service = 'manicure'}(appointments)
)
```

---

# 2. Álgebra Relacional → SQL

## 2.1

### Álgebra dada

```text
π_{sid}(σ_{rating > 7}(sailors))
```

### SQL equivalente

```sql
SELECT sid
FROM sailors
WHERE rating > 7;
```

---

## 2.2

### Álgebra dada

```text
π_{sname}(σ_{age ≥ 18 ∧ age ≤ 25}(sailors))
```

### SQL equivalente

```sql
SELECT sname
FROM sailors
WHERE age >= 18
  AND age <= 25;
```

---

## 2.3

### Álgebra dada

```text
π_{sname}
(
  sailors ⋈ reserves ⋈ σ_{color = 'red'}(boats)
)
```

### SQL equivalente

```sql
SELECT DISTINCT s.sname
FROM sailors s
JOIN reserves r ON r.sid = s.sid
JOIN boats b ON b.bid = r.bid
WHERE b.color = 'red';
```

---

## 2.4

### Álgebra dada

```text
π_{s1.sid}
(
  ρ_{s1}(sailors)
  ⋈_{s1.rating > s2.rating}
  ρ_{s2}(σ_{sname = 'Bob'}(sailors))
)
```

### SQL equivalente

```sql
SELECT DISTINCT s1.sid
FROM sailors s1
JOIN sailors s2 ON s1.rating > s2.rating
WHERE s2.sname = 'Bob';
```

---

## 2.5

### Álgebra dada

```text
π_{sid}(sailors)
−
π_{s1.sid}
(
  ρ_{s1}(sailors)
  ⋈_{s1.rating < s2.rating}
  ρ_{s2}(sailors)
)
```

### SQL equivalente

```sql
SELECT sid
FROM sailors

EXCEPT

SELECT s1.sid
FROM sailors s1
JOIN sailors s2 ON s1.rating < s2.rating;
```

---

## 2.6

### Álgebra dada

```text
π_{pname}(σ_{color = 'red'}(parts))
```

### SQL equivalente

```sql
SELECT pname
FROM parts
WHERE color = 'red';
```

---

## 2.7

### Álgebra dada

```text
π_{cost}
(
  σ_{color = 'red' ∨ color = 'green'}(parts)
  ⋈ catalog
)
```

### SQL equivalente

```sql
SELECT DISTINCT c.cost
FROM parts p
JOIN catalog c ON c.pid = p.pid
WHERE p.color = 'red'
   OR p.color = 'green';
```

---

## 2.8

### Álgebra dada

```text
π_{sid}
(
  σ_{color = 'red' ∨ color = 'green'}(parts)
  ⋈ catalog
)
```

### SQL equivalente

```sql
SELECT DISTINCT c.sid
FROM parts p
JOIN catalog c ON c.pid = p.pid
WHERE p.color = 'red'
   OR p.color = 'green';
```

---

## 2.9

### Álgebra dada

```text
π_{sname}
(
  π_{sid}
  (
    σ_{color = 'red' ∨ color = 'green'}(parts)
    ⋈ catalog
  )
  ⋈ suppliers
)
```

### SQL equivalente

```sql
SELECT DISTINCT s.sname
FROM suppliers s
JOIN catalog c ON c.sid = s.sid
JOIN parts p ON p.pid = c.pid
WHERE p.color = 'red'
   OR p.color = 'green';
```

---

## 2.10

### Álgebra dada

```text
π_{sname}
(
  σ_{color = 'red'}(parts)
  ⋈ σ_{cost < 100}(catalog)
  ⋈ suppliers
)
```

### SQL equivalente

```sql
SELECT DISTINCT s.sname
FROM suppliers s
JOIN catalog c ON c.sid = s.sid
JOIN parts p ON p.pid = c.pid
WHERE p.color = 'red'
  AND c.cost < 100;
```

---

## 2.11

### Álgebra dada

```text
π_{sname}
(
  σ_{color = 'red'}(parts)
  ⋈ σ_{cost < 100}(catalog)
  ⋈ suppliers
)
∩
π_{sname}
(
  σ_{color = 'green'}(parts)
  ⋈ σ_{cost < 100}(catalog)
  ⋈ suppliers
)
```

### SQL equivalente

```sql
SELECT DISTINCT s.sname
FROM suppliers s
JOIN catalog c ON c.sid = s.sid
JOIN parts p ON p.pid = c.pid
WHERE p.color = 'red'
  AND c.cost < 100

INTERSECT

SELECT DISTINCT s.sname
FROM suppliers s
JOIN catalog c ON c.sid = s.sid
JOIN parts p ON p.pid = c.pid
WHERE p.color = 'green'
  AND c.cost < 100;
```

---

## 2.12

### Álgebra dada

```text
π_{sid}
(
  σ_{color = 'red'}(parts)
  ⋈ σ_{cost < 100}(catalog)
)
∩
π_{sid}
(
  σ_{color = 'green'}(parts)
  ⋈ σ_{cost < 100}(catalog)
)
```

### SQL equivalente

```sql
SELECT DISTINCT c.sid
FROM catalog c
JOIN parts p ON p.pid = c.pid
WHERE p.color = 'red'
  AND c.cost < 100

INTERSECT

SELECT DISTINCT c.sid
FROM catalog c
JOIN parts p ON p.pid = c.pid
WHERE p.color = 'green'
  AND c.cost < 100;
```

---

## 2.13

### Álgebra dada

```text
π_{sid}(suppliers)
−
π_{sid}(catalog)
```

### SQL equivalente

```sql
SELECT sid
FROM suppliers

EXCEPT

SELECT sid
FROM catalog;
```

---

## 2.14

### Álgebra dada

```text
(π_{sid}(catalog) × π_{pid}(parts))
−
π_{sid,pid}(catalog)
```

### SQL equivalente

```sql
SELECT s.sid, p.pid
FROM (SELECT DISTINCT sid FROM catalog) s
CROSS JOIN (SELECT DISTINCT pid FROM parts) p

EXCEPT

SELECT sid, pid
FROM catalog;
```

---

## 2.15

### Álgebra dada

```text
π_{name}(σ_{salary > 1000 ∧ age < 30}(employees))
```

### SQL equivalente

```sql
SELECT name
FROM employees
WHERE salary > 1000
  AND age < 30;
```

---

## 2.16

### Álgebra dada

```text
π_{b.name}
(
  ρ_b(employees)
  ⋈_{b.number = sv.boss}
  ρ_sv(supervises)
)
```

### SQL equivalente

```sql
SELECT DISTINCT b.name
FROM employees b
JOIN supervises sv ON b.number = sv.boss;
```

---

## 2.17

### Álgebra dada

```text
π_{number}(employees)
−
π_{boss}(supervises)
```

### SQL equivalente

```sql
SELECT number
FROM employees

EXCEPT

SELECT boss
FROM supervises;
```

---

## 2.18

### Álgebra dada

```text
π_{name, phone}
(
  clients ⋈ σ_{service = 'haircut'}(appointments)
)
```

### SQL equivalente

```sql
SELECT DISTINCT c.name, c.phone
FROM clients c
JOIN appointments a ON a.cid = c.cid
WHERE a.service = 'haircut';
```

---

## 2.19

### Álgebra dada

```text
π_{cid}(clients)
−
π_{cid}(appointments)
```

### SQL equivalente

```sql
SELECT cid
FROM clients

EXCEPT

SELECT cid
FROM appointments;
```

---

## 2.20

### Álgebra dada

```text
π_{c.name, s.name}
(
  ρ_c(clients)
  ⋈_{c.cid = a.cid}
  ρ_a(appointments)
  ⋈_{a.sid = s.sid}
  ρ_s(staff)
)
```

### SQL equivalente

```sql
SELECT DISTINCT c.name AS cliente, s.name AS staff
FROM clients c
JOIN appointments a ON c.cid = a.cid
JOIN staff s ON a.sid = s.sid;
```
