# 1. SQL → Álgebra Relacional

## 1.1 Vuelos cuyo destino es New Delhi

### SQL dado

```sql
SELECT *
FROM flight
WHERE dest = 'New Delhi';
```

### Álgebra Relacional

```text
σ_{dest = 'New Delhi'}(flight)
```

---

## 1.2 Nombres de pasajeros con al menos una reserva

### SQL dado

```sql
SELECT DISTINCT p.pname
FROM passenger p
JOIN booking b ON b.pid = p.pid;
```

### Álgebra Relacional

```text
π_{pname}(passenger ⋈_{passenger.pid = booking.pid} booking)
```

---

## 1.3 Vuelos que operan a las 16:00 tanto el 2020-12-01 como el 2020-12-02

### SQL dado

```sql
SELECT *
FROM flight
WHERE fdate = DATE '2020-12-01' AND time = '16:00'
INTERSECT
SELECT *
FROM flight
WHERE fdate = DATE '2020-12-02' AND time = '16:00';
```

### Álgebra Relacional

```text
σ_{fdate = '2020-12-01' ∧ time = '16:00'}(flight)
∩
σ_{fdate = '2020-12-02' ∧ time = '16:00'}(flight)
```

---

## 1.4 Pasajeros sin reservas, mostrando pid y nombre

### SQL dado

```sql
SELECT p.pid, p.pname
FROM passenger p
WHERE p.pid NOT IN (SELECT pid FROM booking);
```

### Álgebra Relacional

```text
π_{pid, pname}(passenger)
−
π_{pid, pname}(passenger ⋈_{passenger.pid = booking.pid} booking)
```

---

## 1.5 Pasajeros masculinos asociados a la agencia Jet

### SQL dado

```sql
SELECT DISTINCT p.pid, p.pname, p.pcity
FROM passenger p
JOIN booking b ON b.pid = p.pid
JOIN agency  a ON a.aid = b.aid
WHERE p.pgender = 'Male' AND a.aname = 'Jet';
```

### Álgebra Relacional

```text
π_{pid, pname, pcity}
(
  σ_{pgender = 'Male' ∧ aname = 'Jet'}
  (
    passenger ⋈_{passenger.pid = booking.pid} booking
              ⋈_{booking.aid = agency.aid} agency
  )
)
```

---

# 2. Álgebra Relacional → SQL

## 2.1 Vuelos desde Chennai hacia New Delhi

### Álgebra dada

```text
σ_{src = 'Chennai' ∧ dest = 'New Delhi'}(flight)
```

### SQL equivalente

```sql
SELECT *
FROM flight
WHERE src = 'Chennai'
  AND dest = 'New Delhi';
```

---

## 2.2 FID de vuelos reservados por el pasajero 123 con destino Chennai

### Álgebra dada

```text
π_{fid}
(
  σ_{pid = 123}(booking)
  ⋈
  σ_{dest = 'Chennai'}(flight)
)
```

### SQL equivalente

```sql
SELECT DISTINCT b.fid
FROM booking b
JOIN flight f ON f.fid = b.fid
WHERE b.pid = 123
  AND f.dest = 'Chennai';
```

---

## 2.3 Agencias que están en la misma ciudad que el pasajero 123

### Álgebra dada

```text
π_{aname}
(
  agency ⋈_{agency.acity = passenger.pcity}
  σ_{pid = 123}(passenger)
)
```

### SQL equivalente

```sql
SELECT DISTINCT a.aname
FROM agency a
JOIN passenger p ON a.acity = p.pcity
WHERE p.pid = 123;
```

---

## 2.4 Vuelos que operan a las 16:00 el 2020-12-01 o el 2020-12-02

### Álgebra dada

```text
σ_{fdate = '2020-12-01' ∧ time = '16:00'}(flight)
∪
σ_{fdate = '2020-12-02' ∧ time = '16:00'}(flight)
```

### SQL equivalente

```sql
SELECT *
FROM flight
WHERE fdate = DATE '2020-12-01'
  AND time = '16:00'

UNION

SELECT *
FROM flight
WHERE fdate = DATE '2020-12-02'
  AND time = '16:00';
```

---

## 2.5 Agencias en las que el pasajero 123 no tiene reservas

### Álgebra dada

```text
π_{aname}(agency)
−
π_{aname}
(
  agency ⋈_{agency.aid = booking.aid}
  σ_{pid = 123}(booking)
)
```

### SQL equivalente

```sql
SELECT aname
FROM agency

EXCEPT

SELECT DISTINCT a.aname
FROM agency a
JOIN booking b ON a.aid = b.aid
WHERE b.pid = 123;
```

---

# SQL opcional completo para crear tablas y datos de prueba

```sql
DROP TABLE IF EXISTS booking;
DROP TABLE IF EXISTS flight;
DROP TABLE IF EXISTS agency;
DROP TABLE IF EXISTS passenger;

CREATE TABLE passenger (
    pid INT PRIMARY KEY,
    pname VARCHAR(100),
    pgender VARCHAR(20),
    pcity VARCHAR(100)
);

CREATE TABLE agency (
    aid INT PRIMARY KEY,
    aname VARCHAR(100),
    acity VARCHAR(100)
);

CREATE TABLE flight (
    fid INT PRIMARY KEY,
    fdate DATE,
    time VARCHAR(10),
    src VARCHAR(100),
    dest VARCHAR(100)
);

CREATE TABLE booking (
    pid INT,
    aid INT,
    fid INT,
    fdate DATE,
    PRIMARY KEY (pid, aid, fid, fdate),
    FOREIGN KEY (pid) REFERENCES passenger(pid),
    FOREIGN KEY (aid) REFERENCES agency(aid),
    FOREIGN KEY (fid) REFERENCES flight(fid)
);

INSERT INTO passenger VALUES
(123, 'Juan Perez', 'Male', 'Chennai'),
(124, 'Maria Gomez', 'Female', 'Delhi'),
(125, 'Carlos Ruiz', 'Male', 'Mumbai'),
(126, 'Ana Torres', 'Female', 'Chennai');

INSERT INTO agency VALUES
(1, 'Jet', 'Chennai'),
(2, 'TravelPlus', 'Delhi'),
(3, 'FlyFast', 'Mumbai'),
(4, 'SkyWorld', 'Chennai');

INSERT INTO flight VALUES
(101, DATE '2020-12-01', '16:00', 'Chennai', 'New Delhi'),
(102, DATE '2020-12-02', '16:00', 'Mumbai', 'New Delhi'),
(103, DATE '2020-12-01', '18:00', 'Delhi', 'Chennai'),
(104, DATE '2020-12-02', '16:00', 'Chennai', 'Chennai'),
(105, DATE '2020-12-03', '12:00', 'Mumbai', 'Delhi');

INSERT INTO booking VALUES
(123, 1, 103, DATE '2020-12-01'),
(123, 2, 104, DATE '2020-12-02'),
(124, 1, 101, DATE '2020-12-01'),
(125, 3, 102, DATE '2020-12-02');
```
