# IA de voz con privacidad desde el diseño: aviso obligatorio de IA, procesamiento europeo y control granular de retención

![IA de voz con privacidad desde el diseño: aviso obligatorio de IA, procesamiento europeo y control granular de retención](header.png)

Cuando una empresa evalúa agentes de voz con IA para atención al cliente, gestión de citas o recepción de pacientes, la fluidez conversacional gana la demo; pero **la confianza y la privacidad deciden si el sistema llega alguna vez a producción.**

Las interacciones por voz conllevan riesgos distintos a los de un chat de texto. Quien llama habla con naturalidad, comparte datos personales sobre la marcha y espera saber si está hablando con una persona o con un sistema automatizado. Al mismo tiempo, los equipos de seguridad y privacidad necesitan respuestas claras antes de aprobar el despliegue: *¿Dónde se procesa el audio en tiempo real? ¿Podemos desactivar el almacenamiento de transcripciones? ¿Cómo garantizamos que cada persona reciba el aviso de IA sin depender de instrucciones en el prompt que puedan olvidarse o sobrescribirse?*

En **Orbitali**, los controles de privacidad no son un añadido posterior en una página legal. Se aplican directamente dentro del propio runtime de voz en tiempo real. Así es como Orbitali ayuda a construir agentes de voz transparentes y privados desde la base.

---

## 1. Aviso obligatorio de identidad de IA con comportamiento fail-closed

Confiar en una frase dentro del prompt como *«Di siempre al cliente que eres una IA»* es frágil. Las instrucciones largas pierden peso, distintos miembros del equipo editan el saludo y un giro inesperado en la conversación puede hacer que el agente omita el aviso inicial.

En Orbitali, el aviso de identidad de IA pertenece al propio runtime y se aplica de forma obligatoria en **cada llamada entrante, llamada saliente y sesión de voz en navegador**:

* **Entregado antes que cualquier otra acción:** Cada interacción comienza con una frase breve y localizada que identifica al asistente como una IA antes del saludo configurado o de cualquier actividad sustantiva del agente.
* **Plantillas aprobadas con gramática natural:** Seleccionas una plantilla oficial para cada agente —incluidas opciones que interpolan el nombre del agente—, mientras el runtime gestiona automáticamente el idioma (como inglés de EE. UU., español de España y español de EE. UU.) y la concordancia gramatical acorde al perfil de voz elegido.
* **No se puede desactivar ni contradecir:** El aviso no puede dejarse vacío, sustituirse por un texto arbitrario ni contradecirse con el saludo personalizado.
* **Ejecución fail-closed:** Si el aviso obligatorio no puede solicitarse, generarse o entregarse, la interacción se detiene de forma segura en lugar de continuar en silencio sin advertir a quien llama.
* **Evidencia mínima de entrega, sin contenido del usuario:** Para ofrecer trazabilidad verificable sin crear un nuevo riesgo de privacidad, Orbitali registra únicamente metadatos mínimos de entrega: identificador y versión de la plantilla, idioma, canal, marca de tiempo y estado de entrega. Nunca se añade audio, transcripciones ni números de teléfono a la evidencia del aviso.

Orbitali aplica automáticamente este aviso de proveedor, manteniendo una frontera clara respecto a tus propias obligaciones legales: cualquier texto específico de tu organización —como avisos de grabación de llamadas, enlaces de privacidad o comunicaciones sectoriales— se configura aparte para reproducirse justo después de la frase obligatoria.

---

## 2. Procesamiento europeo explícito para voz y conocimiento

Para organizaciones europeas —y empresas globales que atienden a clientes en Europa— saber *dónde* se procesan el audio en directo y los embeddings de conocimiento es un requisito irrenunciable.

En Orbitali, las sesiones de voz en tiempo real, el razonamiento y los embeddings de documentos en producción están configurados explícitamente para **procesamiento en Europa**. En lugar de redirigir el tráfico silenciosamente fuera de la región si falta una configuración o es inválida, el runtime opera en modo **fail-closed**, garantizando previsibilidad real sobre los límites regionales en producción.

---

## 3. Retención granular y modo sin almacenamiento de transcripciones

No todos los flujos de voz deben conservar los mismos registros operativos. Un equipo de soporte SaaS puede necesitar 30 días de logs para diagnosticar incidencias, mientras que una clínica médica, una aseguradora o un servicio financiero pueden exigir minimización estricta desde el primer día.

Orbitali permite configurar los plazos de retención de forma independiente para cada categoría de datos:

* **Metadatos de llamada**
* **Transcripciones de conversación**
* **Registros de invocación de herramientas**
* **Documentos y fragmentos de conocimiento**
* **Métricas de uso de modelos**
* **Logs de ejecución del agente**

Cuando un caso de uso exige la máxima minimización, **puedes desactivar por completo el almacenamiento de transcripciones y de payloads de herramientas.** Las tareas programadas de retención aplican el borrado automático al cumplirse cada plazo, y el registro del runtime enmascara de forma automática los datos personales conocidos y secretos para evitar fugas accidentales durante el diagnóstico técnico.

---

## 4. Fronteras arquitectónicas limpias para reducir la exposición

Los controles de privacidad del runtime funcionan aún mejor cuando se combinan con una arquitectura que evita duplicar datos innecesariamente:

1. **Mantén los registros de clientes en tu propio backend:** Con los agentes webhook de Orbitali, tu backend entrega contexto dinámico por llamada mediante `agent:assistant-request` y ejecuta acciones transaccionales mediante `agent:tool-call`, firmadas con HMAC-SHA256 (`x-orbitali-signature`). Tu CRM, historial clínico o sistema de reservas sigue siendo la única fuente de verdad.
2. **Minimiza los payloads de herramientas:** Configura tus endpoints para devolver únicamente los campos JSON estructurados y compactos que el agente necesita para responder. Nunca devuelvas credenciales, tokens de acceso, datos de pago ni información personal sobrante en la respuesta de una herramienta: todo lo que recibe el modelo puede ser pronunciado o registrado.
3. **Usa tokens efímeros para voz en el navegador:** Al integrar un agente de voz de Orbitali en una aplicación web, nunca expongas tu clave API de larga duración en el código del navegador. En su lugar, haz que tu backend genere una sesión efímera mediante `POST /public/v1/agents/{agent_id}/realtime-sessions` y envíe al cliente únicamente la `websocketUrl` temporal, que caduca a los 60 segundos.

---

## 5. Lista rápida de privacidad antes de salir a producción

Antes de conectar un agente de voz a un número de teléfono real o a tu aplicación web, repasa cinco comprobaciones clave:

1. **Elige la plantilla de aviso adecuada:** Selecciona una plantilla aprobada de identidad de IA en el idioma de tu agente y configura justo después los avisos de grabación o privacidad que requiera tu actividad.
2. **Define la retención por categoría de forma consciente:** Ajusta los días de conservación de metadatos, transcripciones, payloads de herramientas y logs a tu política interna, y desactiva el almacenamiento de transcripciones o payloads cuando no sea necesario.
3. **Firma y verifica cada webhook:** Configura un `serverSecret` robusto en tus agentes webhook y valida `x-orbitali-signature` sobre el cuerpo sin modificar de la petición antes de ejecutar cualquier acción en tu backend.
4. **Audita entradas y salidas de herramientas:** Elimina campos personales innecesarios tanto de los prompts dinámicos como de las respuestas JSON para que solo entre en la sesión de voz el contexto imprescindible.
5. **Define el traspaso humano y el consentimiento:** Asegúrate de que quien llama pueda pasar con una persona cuando haga falta, y verifica que cualquier recordatorio o llamada saliente controlada cuente con consentimiento claro y respete los horarios locales permitidos.

---

## La confianza también forma parte del runtime

A los clientes no les importa hablar con un recepcionista de IA rápido y resolutivo, siempre que la experiencia sea transparente desde el primer segundo, respete sus datos y opere bajo garantías claras.

Al combinar **aviso de identidad de IA fail-closed, procesamiento de voz en Europa, retención configurable hasta cero almacenamiento de transcripciones y fronteras limpias con tu backend**, **Orbitali** permite a equipos de producto y empresas desplegar IA de voz en tiempo real con total tranquilidad.

*¿Estás diseñando un flujo de voz con privacidad desde el inicio? Descubre Orbitali en [orbitali.ai](https://orbitali.ai) o escribe a nuestro equipo a `info@orbitali.ai`.*
