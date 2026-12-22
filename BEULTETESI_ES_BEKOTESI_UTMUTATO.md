# 4NO 24VDC 30A Relémodul — Beültetési és Bekötési Útmutató (Assembly Guide)

Ez a dokumentum a **4 csatornás, 24 VDC tekercsfeszültségű, 30 A-es (NO) relémodul** teljes beültetési (assembly) és bekötési útmutatója.

---

## 1. Panel adatok és gyártási ajánlás

| Paraméter | Érték |
|---|---|
| **NYÁK méret** | `115,0 × 74,0 mm` (`4527,56 × 2913,39 mil`) |
| **Rétegszám** | 2 réteg (Top + Bottom) |
| **Ajánlott rézvastagság** | **2 oz** (`70 µm`) a 24–30 A-es üzemi áramhoz |
| **Rögzítőfuratok** | 4 db M3 (`H1–H4`) a négy sarokban |
| **Vezérlő (tekercs) feszültség** | `24 V DC` (`COIL`: `A1 = +24V`, `A2 = 0V`) |
| **Kapcsolt csatornák** | 4× független `NO` (alaphelyzetben nyitott) érintkező |

---

## 2. Alkatrészlista (BOM)

| Jelölés (Designator) | Darab | Típus / Alkatrész neve | Oldal (Beültetés) | Szerepe |
|---|---|---|---|---|
| `K1, K2, K3, K4` | 4 db | `T9AS1D12-24` | **Top** (felső oldal) | 24 VDC, 30 A-es 1NO teljesítményrelé |
| `J_IN, J_OUT` | 2 db | `HB9500M-9.5-04P-13-00A` | **Top** (felső oldal) | 4 pólusú, 9,5 mm raszterű nagyáramú sorkapocs (4 mm² / 30 A) |
| `COIL` | 1 db | `HB9500-9.5-2P` | **Top** (felső oldal) | 2 pólusú, 9,5 mm raszterű sorkapocs a 24 V tekercstáphoz |
| `D1` | 1 db | `1N4007` (DO-41) | **Top** (felső oldal) | Szabadonfutó védődióda a tekercs visszarúgása ellen |
| `D2, D3, D4, D5` | 4 db | `SMBJ28CA` (`SMBJ28CA_C1973138`) | **Bottom** (alsó oldal!) | Kétirányú TVS túlfeszültség-védő dióda (ívkioltás nyitáskor) |

---

## 3. 3D látványképek (Beültetett állapot)

### Felső oldal (Top)
![Felső oldal elölnézet](docs/3d_top_front.jpg)
![Felső oldal hátulnézet](docs/3d_top_rear.jpg)

### Alsó oldal (Bottom)
![Alsó oldal feliratokkal](docs/3d_bottom_front.jpg)
![Alsó oldal másik nézet](docs/3d_bottom_alt.jpg)

---

## 4. Beültetési sorrend lépésről lépésre

### 1. lépés — Alsó oldal: SMD TVS-diódák (`D2–D5`)
> **Fontos:** Célszerű először a hátoldali SMD diódákat beforrasztani, amíg a felső oldalon nincsenek magas alkatrészek (a panel laposan felfekszik az asztalra).

1. Fordítsd meg a nyákot (**Bottom** oldal felfelé).
2. A négy relé alatt található 4 db `SMBJ28CA` (`D2, D3, D4, D5`) forrasztópárnára forraszd fel a TVS-diódákat.
3. **Polaritás:** Az `SMBJ28CA` **kétirányú** TVS-dióda (`CA` jelölés), ezért **mindkét irányban helyesen működik**, nem lehet fordítva beültetni.

### 2. lépés — Felső oldal: `D1` szabadonfutó dióda (`1N4007`)
1. Fordítsd vissza a panelt (**Top** oldal felfelé).
2. Ültesd be a `D1` (`1N4007`) diódát a jobb alsó sarokba (`COIL` mellett, a `H2` furat felett/balra).
3. **Polaritás (NAGYON FONTOS!):**
   - A dióda **ezüst/fehér csíkos vége (`K` – katód)** a **jobb oldali** (`K` feliratú, `+24V_COIL`) furatba kerüljön!
   - A **nem csíkos vége (`A` – anód)** a **bal oldali** (`A` feliratú, `0V_COIL`) furatba kerüljön!
   - *(Fordított beültetés esetén a 24 V táp bekapcsolásakor azonnal rövidzárlatot okoz!)*

### 3. lépés — Felső oldal: Relék (`K1–K4`)
1. Ültesd be a 4 db `T9AS1D12-24` relét a helyére (`K4 | K3 | K2 | K1` sorrendben balról jobbra).
2. A lábak kiosztása miatt a relék csak egyféleképpen mennek be a furatokba.
3. Forraszd meg alaposan a **nagyáramú érintkező lábakat** (vastag lábak) és a tekercslábakat is — a vastag lábakhoz érdemes kicsit nagyobb hőmérsékletű / teljesítményű pákát és bővebb ónt használni, hogy a réz jól átmelegedjen.

### 4. lépés — Felső oldal: Sorkapcsok (`J_IN`, `J_OUT`, `COIL`)
1. Ültesd be a **`J_IN`** (felső él, 4 pólusú) és a **`J_OUT`** (alsó él, 4 pólusú) sorkapcsokat úgy, hogy a **kábelbemeneti nyílásuk a nyák külső széle felé** nézzen.
2. Ültesd be a **`COIL`** (jobb alsó él, 2 pólusú) csavaros sorkapcsot szintén úgy, hogy a kábelnyílás kifelé nézzen.
3. Forraszd meg az összes sorkapocs-lábat mindkét oldali gyűrűvel együtt.

---

## 5. Bekötési útmutató

### A) Vezérlő feszültség (`COIL` sorkapocs)
| Sorkapocs láb | Felirat a nyákon | Jelentés |
|---|---|---|
| **1. láb (bal, szögletes pad)** | `A1(+24V)` / `1:A1(+24V)` | `+24 V DC` vezérlő bemenet (mind a 4 relé tekercse egyszerre húz be) |
| **2. láb (jobb, kerek pad)** | `A2(0V)` / `2:A2(0V)` | `0 V` (GND) |

### B) Nagyáramú bemenet és kimenet (`J_IN` → relé → `J_OUT`)
A 4 csatorna egymástól független `NO` érintkezőpár. A könnyebb rendszerezés érdekében az **1–2. csatorna a `+`**, a **3–4. csatorna a `-`** ág:

| Csatorna | Bemenet (`J_IN`) | Kimenet (`J_OUT`) | Jelölés a nyákon |
|---|---|---|---|
| **CH1** | `J_IN` 1. láb | `J_OUT` 1. láb | `+` (`1: IN_(+)` → `1: OUT_(+)`) |
| **CH2** | `J_IN` 2. láb | `J_OUT` 2. láb | `+` (`2: IN_(+)` → `2: OUT_(+)`) |
| **CH3** | `J_IN` 3. láb | `J_OUT` 3. láb | `-` (`3: IN_(-)` → `3: OUT_(-)`) |
| **CH4** | `J_IN` 4. láb | `J_OUT` 4. láb | `-` (`4: IN_(-)` → `4: OUT_(-)`) |

> **Figyelem:** A `J_IN` csatlakozó a felső élen 180°-kal el van forgatva, ezért felülről nézve balról jobbra a lábsorrend **`4, 3, 2, 1`** (bal oldalon a két `-`, jobb oldalon a két `+`), míg alul a `J_OUT` lábsorrendje balról jobbra **`1, 2, 3, 4`** (bal oldalon a két `+`, jobb oldalon a két `-`).

---

## 6. Első bekapcsolás előtti ellenőrzőlista

1. **Szemrevételezés:** Nincs-e ónhíd (zárlat) a `D2–D5` diódák két lába vagy a `COIL` / sorkapcsok lábai között.
2. **`D1` polaritás:** A csíkos vég (`K`) biztosan a jobb oldali (`+24V`) oldalon van.
3. **Multiméteres próba (táp nélkül):**
   - Mérd meg az ellenállást a `COIL` 1-es és 2-es lába között — egy irányban a relétekercsek párhuzamos ellenállását kell mérned (kb. `150–170 Ω` a 4 db `T9AS1D12-24` esetén), nem lehet `0 Ω` rövidzárlat!
   - A `J_IN` és `J_OUT` megfelelő lábai (`CH1–CH4`) között áram nélkül szakadásnak (`OL`) kell lennie.
4. **Teszt `24 V DC`-vel:** Ha `24 V`-ot adsz a `COIL` (`A1 = +24V`, `A2 = 0V`) kapcsokra, a 4 relé kattanva behúz, és a `J_IN` ↔ `J_OUT` megfelelő lábai között `0 Ω` közeli átmenet mérhető.
