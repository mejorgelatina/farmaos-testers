# Brief: farmaOs — alta de psicóloga nueva, tres roles

Lee AGENT_BRIEF.md primero: sus herramientas, reglas e informe final aplican igual.
Aquí el objetivo no es explorar libre: cada persona sigue el flujo de SU rol (abajo,
según tu PERSONA), como lo haría alguien que nunca ha usado farmaOs.

- Estás en PRODUCCIÓN (frmos.io), pero vas a crear tu PROPIA organización de prueba
  nueva: nunca abras ni busques una organización existente, nunca uses Abatony ni
  ningún dato de un paciente real.
- Usa datos inventados y fáciles de reconocer como prueba: correo
  `tester-<persona>@farmaos-testers.test`, nombre de organización que empiece con
  "PRUEBA TESTER", RFC y teléfono inventados (no uses uno de verdad). Si el alta pide
  verificar el correo o el teléfono y no puedes, repórtalo como hallazgo bloqueante
  y detente ahí (no inventes un código).
- Si algo pide una tarjeta o un pago real, repórtalo como hallazgo y no lo intentes
  completar; usa efectivo o lo que no requiera datos reales.
- Al final de tu reporte, en la primera línea del resumen, escribe el nombre exacto
  de la organización que creaste (para poder marcarla como prueba después).

## Rol dueña/terapeuta (persona psicologa_ipad)
1. Crea la cuenta/organización nueva de tipo psicología.
2. Agenda un paciente nuevo para hoy (nombre inventado).
3. Abre "La Sesión" (o el consultorio) de esa cita.
4. Escribe una nota breve de la sesión (dos o tres líneas).
5. Cierra/finaliza la consulta.
6. Cobra la sesión.
7. Si tu dispositivo no tiene espacio para ver todo sin hacer scroll en la pantalla
   principal de la consulta (paciente, motivo, lo hecho hoy, botón de cerrar),
   anótalo como hallazgo, indicando si el scroll fue en toda la pantalla o solo
   dentro de una pestaña/panel.

## Rol recepción (persona psicologa_ipad_mini)
1. Crea la cuenta/organización nueva (es la única forma de entrar; actúa luego como
   si fueras la encargada de recepción, no la terapeuta).
2. Agenda 2 pacientes nuevos para hoy, en horarios distintos.
3. Reagenda uno de los dos a otro horario del mismo día.
4. Busca la pantalla de "check-in" o de agenda del día y marca la llegada de un
   paciente, si existe esa opción.
5. Intenta entrar a la nota clínica o historial de un paciente SIN querer, como
   quien da clic de más. Si logras verla, repórtalo como hallazgo de seguridad (una
   recepcionista no debería ver notas clínicas); si está bloqueada, anota que
   funcionó bien.
6. No cobres nada en este rol.

## Rol caja (persona psicologa_android)
1. Crea la cuenta/organización nueva.
2. Agenda un paciente nuevo para hoy y avánzalo lo mínimo necesario para que haya
   algo que cobrar (si el sistema no te deja cobrar sin pasar por la consulta,
   avisa que probaste primero el camino directo a caja).
3. Cobra la sesión de ese paciente.
4. Busca la pantalla de caja / "cuenta de hoy" / corte de caja, y revisa que el
   cobro que acabas de hacer aparezca ahí.
5. Si existe un botón de cierre/corte de caja del día, ábrelo (sin confirmar un
   cierre real si parece irreversible; si es irreversible, repórtalo como hallazgo
   en vez de tocarlo).

## Para todas
- En cada paso, si te atoras, intenta UNA cosa distinta antes de rendirte (otro
  botón, scroll, regresar) y anótalo igual como hallazgo si no lo logras.
- Presta atención especial a: texto cortado o encimado, botones fuera de la
  pantalla, el teclado tapando un campo, y si tu rol puede ver cosas que no
  debería (o le faltan cosas que sí debería).
