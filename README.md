<!-- ===== CABECERA ANIMADA ===== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=220&section=header&text=Roger%20Retuerto&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Ingenier%C3%ADa%20de%20Sistemas%20%C2%B7%20Datos%20%C2%B7%20Soporte%20TI&descSize=20&descAlignY=58" alt="Cabecera" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=900&color=58A6FF&center=true&vCenter=true&width=720&lines=%F0%9F%8E%93+Estudiante+de+Ing.+de+Sistemas+%287%C2%BA+ciclo%29;%F0%9F%97%84%EF%B8%8F+SQL+Server+%7C+An%C3%A1lisis+de+Datos;%F0%9F%8E%AE+Luau+%7C+Roblox+Studio+%7C+POO;%F0%9F%9B%A0%EF%B8%8F+Soporte+de+Sistemas+TI;%F0%9F%9A%80+Buscando+mi+primera+oportunidad" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/📍_Lima,_Perú-1f6feb?style=for-the-badge" alt="Ubicación" />
  <img src="https://img.shields.io/badge/⚡_Disponibilidad-Inmediata-2ea043?style=for-the-badge" alt="Disponibilidad" />
  <img src="https://img.shields.io/badge/🌎_Inglés-B2-f0883e?style=for-the-badge" alt="Inglés" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/roger-r-96ba7a456/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:[TU_CORREO]"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## 👋 ¿Quién soy?

Estudiante de **Ingeniería de Sistemas e Informática (7.º ciclo, UTP)** con base en lógica de programación, programación orientada a objetos y bases de datos SQL.
Busco una **oportunidad inicial en sistemas, soporte TI o desarrollo de software**, donde pueda aportar *pensamiento lógico, aprendizaje autónomo y enfoque práctico*.

| 🎓 Formación | 🎯 Objetivo | 🌎 Idiomas |
|:---:|:---:|:---:|
| Ing. de Sistemas · UTP | Sistemas · Soporte TI · Desarrollo | Español nativo · Inglés B2 |

---

## 🧰 Mi stack, explicado

<p align="center">
  <img src="https://skillicons.dev/icons?i=lua,git,github,vscode&theme=dark" alt="Stack" />
  <img src="https://img.shields.io/badge/Roblox_Studio-00A2FF?style=for-the-badge&logo=roblox&logoColor=white" alt="Roblox Studio" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
</p>

| Tecnología | ¿Para qué la uso? | Nivel |
|:---|:---|:---:|
| 🟦 **Luau / Roblox Studio** | Mi proyecto personal Egg World: Reborn | 🟩🟩🟩⬜⬜ |
| 🗄️ **SQL Server** | Consultas sobre la base Northwind | 🟩🟩🟩⬜⬜ |
| 🧠 **Lógica y POO** | Base de todos mis proyectos | 🟩🟩🟩⬜⬜ |
| 🔀 **Git y GitHub** | Control de versiones | 🟩🟩⬜⬜⬜ |
| 🐍 **Python** · 🔷 **C#** · ☕ **Java** | En aprendizaje | 🟩🟩⬜⬜⬜ |

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cs,java&theme=dark" alt="En aprendizaje" />
</p>

---

## 🥚 Proyecto estrella: Egg World: Reborn

*Proyecto personal · Roblox Studio · Luau*

Así funciona la arquitectura que diseñé. Cada flecha es una comunicación entre capas:

```mermaid
flowchart LR
    A([🎮 Cliente / Jugador]) -->|Evento remoto| B{🔐 Validación<br/>de solicitudes}
    B -->|✅ Válida| C[⚙️ Servicios del servidor]
    B -->|❌ Rechazada| X([🚫 Bloqueada])
    C --> D[👤 Jugadores]
    C --> E[🎒 Inventario]
    C --> F[🐾 Mascotas]
    C --> G[💰 Economía]
    C --> H[📜 Misiones]
    C --> I[📈 Progresión]
    D & E & F & G & H & I --> J[(💾 Sistema de datos)]
    C --> K[🌍 11 Biomas<br/>huevos y recompensas]
```

<details>
<summary><b>🧩 1. Arquitectura modular por servicios</b> (clic para abrir)</summary>
<br>

- **Qué hice:** separé en servicios los sistemas de jugadores, datos, inventario, mascotas, economía, misiones y progresión.
- **Por qué:** cada módulo se puede cambiar o corregir sin romper los demás.
</details>

<details>
<summary><b>🔐 2. Comunicación cliente-servidor segura</b></summary>
<br>

- **Qué hice:** estructuré el registro de eventos remotos y la validación de cada solicitud.
- **Por qué:** el servidor nunca debe confiar en lo que envía el cliente.
</details>

<details>
<summary><b>🎲 3. Aparición de huevos y recompensas por bioma</b></summary>
<br>

- **Qué hice:** desarrollé la lógica de aparición continua de huevos y recompensas, con el mundo organizado en **11 biomas**.
- **Por qué:** cada bioma tiene su propia identidad y progresión.
</details>

<details>
<summary><b>📊 4. Configuración y consistencia de datos</b></summary>
<br>

- **Qué hice:** organicé configuraciones de biomas, huevos y rarezas, y revisé la consistencia de las probabilidades.
- **Por qué:** unas probabilidades mal balanceadas rompen la economía del juego.
</details>

---

## 🗄️ Práctica de bases de datos

*SQL Server · Base de datos Northwind*

> Ejercicios de **consultas y exploración de información** en una base de datos relacional de ejemplo.

---

## 🧊 Mi actividad en 3D
<p align="center">
  <img src="https://raw.githubusercontent.com/F1ng-Css/F1ng-Css/main/profile-3d-contrib/profile-night-rainbow.svg" alt="Contribuciones en 3D de F1ng-Css" width="100%" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/F1ng-Css/F1ng-Css/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/F1ng-Css/F1ng-Css/output/github-snake.svg" />
    <img src="https://raw.githubusercontent.com/F1ng-Css/F1ng-Css/output/github-snake-dark.svg" alt="Snake de contribuciones" width="100%" />
  </picture>
</p>

---

## 🧠 Competencias

<p align="center">
  <img src="https://img.shields.io/badge/Aprendizaje_autónomo-1f6feb?style=flat-square" />
  <img src="https://img.shields.io/badge/Pensamiento_lógico-8957e5?style=flat-square" />
  <img src="https://img.shields.io/badge/Resolución_de_problemas-2ea043?style=flat-square" />
  <img src="https://img.shields.io/badge/Organización-f0883e?style=flat-square" />
</p>

<p align="center">
  <i>💡 Aprendiendo cada día, un commit a la vez.</i>
</p>

<!-- ===== PIE ANIMADO ===== -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer&reversal=true" width="100%" alt="Pie" />
