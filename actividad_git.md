# 🛠️ Actividad: Control de Versiones en Ingeniería de Software

Este documento resume la actividad práctica de 3 horas sobre la gestión de proyectos con **Git y GitHub**.

---

## 🎯 Objetivo General
Al finalizar, el estudiante podrá gestionar historiales, trabajar con ramas, resolver conflictos de merge y colaborar mediante Pull Requests.

---

## ⏱️ Cronograma de la Sesión
| Bloque | Tema | Duración |
| :--- | :--- | :--- |
| **1** | Fundamentos conceptuales | 30 min |
| **2** | Práctica individual (Git) | 40 min |
| **3** | Ramas y resolución de conflictos | 40 min |
| **4** | Colaboración remota con GitHub | 45 min |
| **5** | Cierre y buenas prácticas | 25 min |

---

## 💻 Comandos Esenciales Practicados

### Configuración y Flujo Básico
* `git init`: Inicializa un repositorio local.
* `git status`: Muestra el estado del árbol de trabajo.
* `git add .`: Agrega todos los cambios al staging area.
* `git commit -m "mensaje"`: Confirma los cambios con un mensaje descriptivo.

### Ramas y Colaboración
* `git branch feature-x`: Crea una nueva rama.
* `git checkout -b feature-x`: Crea una rama y cambia a ella inmediatamente.
* `git merge rama`: Fusiona la rama indicada en la actual.
* `git push -u origin main`: Sube los cambios al repositorio remoto.
* `git pull`: Baja y fusiona cambios desde el remoto.

---

## 👥 Dinámica de Equipo (Bloque 4)
Se simula un entorno real con los siguientes roles:
* **Mantenedor:** Crea el repositorio en GitHub y configura la protección de la rama `main`.
* **Contribuidor A:** Implementa funciones lógicas (ej. área del círculo).
* **Contribuidor B:** Agrega validaciones de entrada.
* **Contribuidor C:** Realiza pruebas (tests) y revisiones de código (*code review*).

---

## 🏆 Criterios de Evaluación
1. **Repositorio (40%):** Mínimo 3 commits con mensajes descriptivos.
2. **Pull Request (30%):** Debe estar completo, comentado y fusionado.
3. **Conflictos (20%):** Resolución correcta de un conflicto de merge provocado.
4. **Participación (10%):** Aportes en la discusión final sobre buenas prácticas.

---

## 📝 Buenas Prácticas Recomendadas
* Usar **Conventional Commits** (ej. `feat:`, `fix:`, `docs:`).
* Configurar un archivo `.gitignore` para no subir archivos basura o sensibles (ej. `node_modules`, `.env`).
* Realizar **Commits Atómicos**: un cambio lógico por cada commit.
