# 🔑 Laboratorio RFID 125 kHz — Flipper Zero

<p align="center">
  <img src="assets/sef-logo.jpg" width="120" alt="SEF Logo">
</p>

<p align="center">
  <b>LABORATORIO PERSONAL DE HARDWARE HACKING — 2026</b><br>
  Apps nativas de Momentum + herramientas de GitHub
</p>

---

## 📋 Qué es / What is this

**ES** — Guía completa del módulo RFID 125 kHz del Flipper Zero. Cubre todas las apps nativas de Momentum, las mejores apps de GitHub (ListEM, Multi Fuzzer, Flipper Wedge, Wiegand Reader, Access Audit, T5577 tools), protocolos soportados, instrucciones de instalación y flujo de trabajo recomendado para auditorías. Documento bilingüe ES/EN.

**EN** — Complete guide to the Flipper Zero 125 kHz RFID module. Covers all Momentum native apps, best GitHub apps (ListEM, Multi Fuzzer, Flipper Wedge, Wiegand Reader, Access Audit, T5577 tools), supported protocols, installation instructions and recommended audit workflow. Bilingual ES/EN document.

---

## 📄 Documento / Document

📥 [**Español (PDF)**](docs/Laboratorio_RFID_Flipper_Zero_ES.pdf)
📥 [**English (PDF)**](docs/RFID_Flipper_Zero_Lab_EN.pdf)

---

## 🛠️ Apps cubiertas / Apps covered

### Nativas de Momentum / Built-in
| App | Función / Function |
|---|---|
| Read / Saved / Add Manually | Leer, guardar y emular tags RFID |
| RFID Detector | Identificar tipo de lector (LF/HF) |
| EM4100 Key Generator | Generar códigos EM4100 |
| RFID Fuzzer | Probar códigos contra un lector |
| T5577 Multiwriter | Escribir en serie en tags T5577 |
| T5577 Raw Writer | Escritura raw en T5577 |

### GitHub
| App | Repositorio | Función / Function |
|---|---|---|
| **ListEM** | [Clawzman/Flipper_ListEM](https://github.com/Clawzman/Flipper_ListEM) | Generador avanzado de diccionarios para todos los protocolos |
| **Multi Fuzzer** | [DarkFlippers/Multi_Fuzzer](https://github.com/DarkFlippers/Multi_Fuzzer) | RFID Fuzzer mejorado con acceso directo al hardware |
| **Flipper Wedge** | [DangerousThings/flipper-wedge](https://github.com/DangerousThings/flipper-wedge) | RFID → teclado HID (USB/BT) |
| **Wiegand Reader** | [lab.flipper.net](https://lab.flipper.net) | Captura señales Wiegand por GPIO |
| **Access Audit** | [matthewkayne/flipper-access-audit](https://github.com/matthewkayne/flipper-access-audit) | Puntuación de riesgo de tarjetas |

---

## 📡 Protocolos soportados / Supported protocols

EM4100 · HID Prox · H10301 · Indala · IoProx · PAC/Stanley · Paradox · Viking · Pyramid · Keri · Nexwatch · Jablotron · Electra · IDTeck · Gallagher · FDX-B

> Todos sin cifrado. Los sistemas modernos (iCLASS SE, SEOS, DESFire) usan 13.56 MHz con cifrado AES y no son compatibles con estas herramientas.

---

## ⚡ Flujo de trabajo / Workflow

```
1. RFID Detector     →  ¿125 kHz o 13.56 MHz?
2. Access Audit      →  Puntuación de riesgo
3. Read              →  Leer tu llavero
4. Saved > Emulate   →  Comprobar que funciona
5. ListEM / Fuzzer   →  Probar vulnerabilidades
6. T5577 Multiwriter →  Copias físicas
7. Flipper Wedge     →  Registrar UIDs en PC
8. Wiegand Reader    →  Capturar tráfico del cable
```

---

## 📂 Estructura del repo / Repo structure

```
RFID_Flipper_lab/
├── README.md
├── assets/
│   └── sef-logo.jpg
└── docs/
    ├── Laboratorio_RFID_Flipper_Zero_ES.pdf
    └── RFID_Flipper_Zero_Lab_EN.pdf
```

---

## ⚠️ Disclaimer

**ES** — Uso exclusivo en dispositivos propios o con autorización explícita del propietario. Este repositorio es un documento de referencia educativo.

**EN** — For use only on your own devices or with explicit owner authorization. This repository is an educational reference document.

---

<p align="center"><b>SEF</b> · Laboratorio Personal de Hardware Hacking · 2026</p>
