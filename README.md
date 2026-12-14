# 🥁 Generador y Clasificador Rítmico

Aplicación web que aplica **teoría de autómatas** a la música: genera patrones rítmicos con **máquinas de Mealy** y los clasifica con **autómatas aceptadores**, según el género.

## Cómo funciona

- **Generador:** una máquina de Mealy produce el patrón; cada estado emite una salida rítmica. Incluye *fills* (variaciones) que se activan con cierta probabilidad.
- **Clasificador:** autómatas finitos aceptadores verifican si una secuencia pertenece a un género.
- **Secuenciador** en el navegador (JavaScript) para escuchar y editar los patrones.

## Tecnologías

Python · Django · JavaScript · HTML/CSS

## Cómo ejecutarlo

```bash
git clone https://github.com/tiagoshan/Generador-y-Clasificador-Ritmico-AFD-.git
cd Generador-y-Clasificador-Ritmico-AFD-
pip install django
python manage.py runserver
```

Abre `http://localhost:8000`.

## Estructura

```
ritmos/automata_logic/
├── automata_base.py        # Máquina de Mealy base
├── mealy_machines.py       # Generadores por género
├── aceptador_machines.py   # Autómatas aceptadores
└── genre_configs.py        # Configuración de cada género
ritmos/static/              # Secuenciador (JS/CSS)
```
