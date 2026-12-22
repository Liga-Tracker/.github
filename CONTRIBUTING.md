# Cómo trabajar en LigaTracker

Esta guía vale para todos los repositorios de la organización. Las decisiones detrás de ella están en
el ADR 0015 (en `ligatracker-docs`).

## Los repositorios

| Repositorio | Contenido |
|---|---|
| `ligatracker` | El código: `apps/`, `packages/`, `infra/` |
| `ligatracker-docs` | Toda la documentación: requisitos, reglas, modelo de datos (DBML), ADR y gestión. Es la fuente de verdad |
| `.github` | Plantillas y flujos de CI compartidos. Es público: no pongas nada del producto aquí |

Clona los dos de producto como carpetas hermanas:

```bash
cd ~/Proyectos
git clone git@github.com:Liga-Tracker/ligatracker.git
git clone git@github.com:Liga-Tracker/ligatracker-docs.git
```

## Flujo de una tarjeta

1. Toma una tarjeta del tablero de la organización. Máximo dos en curso por persona.
2. Crea una **rama corta** (uno a tres días) desde `main`: `feat/hu-1-2-descripcion-corta`,
   `fix/descripcion-corta`, `docs/tema-corto`.
3. Haz commits pequeños con **Conventional Commits**: tipo y ámbito en inglés, descripción en español.
   Ejemplo: `feat(api): agrega el endpoint de salud`.
4. Abre un **pull request** hacia `main`. El título sigue el mismo formato, porque será el mensaje del
   commit al fusionar.
5. El CI debe quedar en verde.
6. **La otra persona del equipo lo revisa y lo aprueba.** Nadie aprueba su propio PR.
7. Se fusiona solo con *squash*. La rama se borra sola.

## Un cambio funcional toca dos repositorios

Si un cambio modifica un requisito, una regla de negocio, una historia o el modelo de datos:

1. Abre el PR de documentación en `ligatracker-docs` y actualiza la trazabilidad
   RF → RN → HU → DBML.
2. Abre el PR de código en `ligatracker` y enlázalos entre sí en la sección "PR hermano".
3. Fusiona primero el de documentación, para que el código siempre apunte a algo que ya es verdad.

Las reglas deportivas no se inventan: si falta una, abre un Issue de "Pregunta de negocio" o propónla
marcada como **A VALIDAR**.

## `main` no tiene protección técnica

Los repositorios privados del plan gratuito de GitHub no permiten proteger `main`. Por eso:

- **No empujes directo a `main`.** Un flujo lo detecta, falla y abre un Issue a tu nombre.
- **No fusiones con el CI en rojo** ni sin la aprobación de la otra persona.
- **No uses `git push --force` en `main`.**

## Seguridad y privacidad

- Nunca subas credenciales, `.env` ni llaves. Gitleaks revisa cada PR, pero es la última defensa.
- No pongas datos personales de usuarios en Issues, PR, registros ni capturas.
- Una fuga de datos entre clientes es el peor defecto posible. No lo abras como Issue público: avisa
  directamente al dueño del producto.
- Activa el segundo factor de autenticación en tu cuenta de GitHub.

## Idioma

- Documentación, interfaz y mensajes al usuario: **español**.
- Código, tablas, columnas, valores de enum y rutas de la API: **inglés**.
