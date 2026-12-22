## Qué cambia

<!-- Una o dos frases: qué y por qué. El título del PR es el mensaje del commit en main
     (Conventional Commits: tipo y ámbito en inglés, descripción en español). -->

Closes #

## PR hermano

<!-- Un cambio funcional abre dos PR enlazados (ADR 0015). Si no aplica, escribe "No aplica". -->

- Documentación / código: Liga-Tracker/...#

## Antes de pedir revisión

- [ ] La tarjeta está en el tablero y este PR la cierra
- [ ] Verifiqué en local lo que cambié (lint, tipos y pruebas; o `verify-docs` y `dbml2sql` en docs)
- [ ] Si cambia un requisito, una regla o el modelo: la trazabilidad RF → RN → HU → DBML está al día
- [ ] Si agrega un endpoint o una tabla con datos de clientes: tiene su control de aislamiento y la prueba que lo comprueba
- [ ] No incluye datos personales, credenciales ni archivos `.env`
- [ ] Cumple la Definition of Done

## Revisión cruzada

Lo revisa y aprueba la otra persona del equipo antes de fusionarse. No se fusiona con el CI en rojo.
Se fusiona solo con *squash*.
