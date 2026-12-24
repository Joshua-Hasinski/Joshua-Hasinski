# Joshua Hasinski

**Precision Metrology & Electro-Mechanical Technician · Industrial Controls (PLC / SCADA) · Parametric Code-CAD & Production SQL/ETL Pipelines**

Greater Akron / Northeast Ohio · [joshhasinski@gmail.com](mailto:joshhasinski@gmail.com) · Live Data Platform: **[summitb2bdata.com](https://summitb2bdata.com)** · Primary Engineering Repository: **[Systems-Design-Portfolio](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio)**

---

### Executive Credentials & Verified Engineering Atlas
**[Technical Resume (PDF)](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/Resume.pdf)** · **[Verified `118`-Competency Engineering Atlas](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/Engineering_Competency_Atlas_2027.md)** (`208` audited technical credentials across 13 disciplines) · **[Capabilities Briefing (PDF)](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/Capabilities-Briefing.pdf)** · **[Executive Skills Overview (PDF)](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/Skills%20Matrix.pdf)**

---

### Applied Engineering & Shop-Floor Focus

- **Industrial Controls, Switchgear QA & Functional Safety:** `IEC 61131-3` Structured Text (**CODESYS Control Win V3 x64**), **Inductive Automation Ignition 8.3** `OPC-UA` tag and critical-alarm binding, `ISO 13849` dual-channel E-Stop discrepancy & `Pilz PNOZ` Safe-Torque-Off (`STO`) interlocks, `IEC 61010-1` `5 kVrms` reinforced galvanic isolation (`ADuM4165BRIZ`), 4-wire Kelvin low-resistance metrology, regulated shop-floor **LOTO / HAZMAT** execution (GOJO Industries), and **Siemens Sinumerik 828D** controller diagnostics (Harvey Performance).
- **Dimensional / Optical Metrology & Parametric ECAD/MCAD:** Micron-tolerance GD&T verification on **Mitutoyo 2-axis optical scopes & comparators** (Harvey Performance), physical **`0.1 mm` structured-light 3D point-cloud scanning** (`Artec Eva Lite` / `Artec Studio 15` at the **Kent State University Design Innovation Hub**), **AutoCAD** & G-code waterjet/additive fabrication, programmatic OpenCASCADE BREP (**`build123d` -> `ISO 10303-21 STEP`**) solid modeling, and single-source **AutoCAD `R12 DXF` + KiCad `.kicad_pcb`** co-generation.
- **Production Cloud-Edge SQL, ETL & Wire-Protocol Hygiene:** Solo architect and operator of **[summitb2bdata.com](https://summitb2bdata.com)** (`56,572+` commercial B2B records served via **Cloudflare Workers & D1 Edge SQL** and automated **Apify** harvesters), backed by `WAL`-mode `SQLite` entity deduplication (`SHA-256` UID locking), `FastAPI` / `Pydantic` validation, and zero-dependency **`RFC 1035` binary UDP DNS-MX** / `RFC 7505` Null-MX packet auditing.
- **Deterministic Multi-Rate Telemetry, AST Static Analysis & OT Security:** **Google Cybersecurity Professional Certificate** (Python, SIEM threat monitoring, `TCP/IP` packet analysis, incident response playbooks), `IEEE 1588 PTPv2` (`CLOCK_TAI`) sub-millisecond ring-buffer fusion, and Python `ast` static-analysis linters catching `ZeroMQ` IPC port collisions and `ISO C99` `>63-character` symbol violations in CI.

---

### Featured Executable & 3D Proofs of Work ([View All 15 Portfolio Artifacts ->](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio))

| Engineering Track | Flagship Portfolio Module | Inspectable / Runnable Verification Artifacts |
| :--- | :--- | :--- |
| **PLC / SCADA & Safety** | **[PLC-SCADA-Safety-Interlock-Cell](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/PLC-SCADA-Safety-Interlock-Cell)** | **[Live Ignition 8.3 Fault-Injection GIF](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/PLC-SCADA-Safety-Interlock-Cell/safety_cell_fault_injection_demo.gif)** + `CODESYS` `PLC_PRG.iecst` + `Ignition 8.3` `OPC-UA` tag JSON: `ISO 13849` `50 ms` dual-channel E-Stop XOR check, LOTO gate, `41.5 C` / `20.0 A` trips & anti-tie-down `R_TRIG` reset |
| **Electrical Test & Hi-Pot QA** | **[Electrical-DFMEA-and-Isolation-Audit](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/Electrical-DFMEA-and-Isolation-Audit)** | Pre-procurement IC datasheet hold ledger (`TI BQ76920` `2S` UVLO catch, `TCA9548A` `I2C` mux, `ADuM4165` `5 kVrms` barrier) + `15.69 uA` single-resistor-short HV `unittest` suite |
| **3D Code-CAD & Metrology** | **[Kinematic-LRU-CAD-and-3D-Metrology](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/Kinematic-LRU-CAD-and-3D-Metrology)** | Browser-rotatable **[3D `Maxwell_Kinematic_LRU_Base.stl`](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/Kinematic-LRU-CAD-and-3D-Metrology/Maxwell_Kinematic_LRU_Base.stl)** (`V - E + F = 2` manifold), `build123d` STEP generator, `22.5%` `FKM` O-ring squeeze & **[3D Scan Clearance Solver](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/Point-Cloud-Metrology-and-CAD-Clearance)** |
| **ECAD / MCAD Automation** | **[Programmatic-ECAD-DXF-and-KiCad-Generator](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/Programmatic-ECAD-DXF-and-KiCad-Generator)** | Compiles one parametric Python dimensional table into AutoCAD `R12` ASCII `.dxf` drawings + KiCad `.kicad_pcb` layouts (`Edge.Cuts`, `4x M2.5` NPTH & `18 mm` `IEC 61010-1` creepage slot) |
| **OT Timing & Static Analysis** | **[Deterministic-Telemetry-and-Edge-ETL](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/Deterministic-Telemetry-and-Edge-ETL)** | `CLOCK_TAI` `+-25.0 ms` bipartite ring-buffer benchmark + `SYNTHETIC_SEED` anti-poisoning gate, paired with **[ZeroMQ AST Port-Topology Auditor](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/ZeroMQ-AST-Port-Topology-Auditor)** |
| **Network & Cloud-Edge SQL** | **[RFC1035-DNS-MX-and-SQLite-Validator](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/RFC1035-DNS-MX-and-SQLite-Validator)** | Raw binary `RFC 1035` UDP DNS-MX client (`0xC0` pointer-bomb loop defense & `RFC 7505` Null-MX filter), **[Edge D1 Hopper ETL](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/Serverless-Edge-SQL-and-Hopper-ETL)** & **[Facility HVAC State-Contradiction QA](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/tree/main/Facility-Environmental-PID-and-State-QA)** |

#### Deep-Dive Hardware, Power-Bus & Washdown Tribology Case Studies (Mermaid Schematics)
1. **[Distributed Mechatronic Test-Cell Overview & Hardware Safety Invariants](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/1-System-Overview.md)**
2. **[Industrial DC Bus Governance, 4S LiFePO4 BMS Derating & Hysteresis Load Shedding](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/2-Power-Allocation-System.md)**
3. **[High-Speed Automated Optical Inspection (AOI) & IEEE 1588 PTPv2 Telemetry Bus](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/3-Sensory-Integration-Network.md)**
4. **[Pre-Procurement DFMEA, FKM/FFKM Washdown Tribology & Harness Flex-Fatigue](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/4-Lifecycle-and-Stress-Simulation.md)**
5. **[Toolless Kinematic Fixture Modularity, Ti-6Al-4V V-Grooves & 0.1 mm 3D Scan Registration](https://github.com/Joshua-Hasinski/Systems-Design-Portfolio/blob/main/5-Modular-Component-Architecture.md)**

---

### Core Technical Stack

| Discipline | Tools, Standards, Controllers & Protocols |
| :--- | :--- |
| **Controls, PLC & Safety** | `CODESYS V3.5` (`IEC 61131-3` ST), `Ignition 8.3` (`OPC-UA`), `Siemens Sinumerik 828D`, `ISO 13849` Dual-Channel STO (`Pilz PNOZ s3`), LOTO / HAZMAT, Multi-Zone HVAC Dew-Point & Hysteresis Control |
| **Electrical Test & Mixed-Signal** | `IEC 61010-1` `5 kVrms` Isolation (`ADuM4165BRIZ`), `24-Bit` Bridge & 4-Wire Kelvin AFEs (`AD7124-8`, `AD5941`), `LiFePO4` BMS Auditing (`TI BQ76920`), `I2C`/`SPI` Muxing (`TCA9548A`, `PCA9685PW`), Zero-Power `EPM` Latches |
| **CAD, ECAD & Metrology** | `Mitutoyo` 2-Axis Optical Scope & Comparator (`GD&T`), `Artec Eva Lite` `0.1 mm` 3D Scanning (`Artec Studio 15`), `AutoCAD` (`R12 DXF`), `build123d` (`ISO 10303-21 STEP`), `KiCad` (`.kicad_pcb`), `Blender` (`bpy` / OptiX), `PA12-CF` / `Ti-6Al-4V` / `FKM` |
| **Data, OT Buses & Security** | `Python 3` (`ast`, `sqlite3` WAL, `struct`, `asyncio`, `unittest`), `Cloudflare D1` & Workers, `ZeroMQ` (`pyzmq`), `IEEE 1588 PTPv2` (`CLOCK_TAI`), `FastAPI` / `Pydantic`, `CUDA` / `cuFFT`, `RFC 1035` UDP DNS, Linux (`systemd` / `cron` / `Git`) |
