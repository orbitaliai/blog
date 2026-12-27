# Voz más allá de la línea telefónica: cómo integrar agentes de IA en tiempo real en tu aplicación web con sesiones efímeras

![Voz más allá de la línea telefónica: cómo integrar agentes de IA en tiempo real en tu aplicación web con sesiones efímeras](header.png)

Cuando los equipos piensan en agentes de voz con IA, suelen imaginar un número de teléfono sonando en recepción o en soporte técnico. La telefonía sigue siendo imprescindible —sobre todo cuando los clientes llaman desde fuera o marcan un número público—, pero muchas interacciones ya nacen directamente dentro de tu aplicación web.

Un usuario está conectado a tu panel SaaS, completando el registro previo en un portal médico o configurando un pedido en tu flujo de compra. Obligarle a coger el teléfono y marcar otro número rompe la experiencia. Al mismo tiempo, construir voz en navegador desde cero —gestionar flujos de audio, reconocimiento de voz, toma de turnos, ejecución de herramientas y seguridad de credenciales en JavaScript— puede bloquear el roadmap de producto durante meses.

Con las **sesiones efímeras en tiempo real de Orbitali**, puedes integrar exactamente el mismo agente de voz con IA que atiende tus líneas telefónicas dentro de cualquier navegador web, sin configuración telefónica, con gestión natural de interrupciones y manteniendo tus claves API protegidas en el servidor.

---

## 1. Un único runtime de voz para llamadas telefónicas y navegador

Mantener un sistema conversacional para llamadas telefónicas y otro bot distinto para usuarios web garantiza inconsistencias: los prompts divergen, las bases de conocimiento se desactualizan y las integraciones de backend acaban duplicadas.

En Orbitali, **las sesiones de voz en navegador se ejecutan exactamente sobre el mismo runtime en tiempo real que las llamadas telefónicas**. Tanto si configuras un agente `static`, `http` o `webhook`, trasladas las mismas capacidades directamente a la web:

* **Audio full-duplex e interrupciones naturales:** Los usuarios hablan por su micrófono con naturalidad y pueden interrumpir al agente a mitad de frase sin retrasos incómodos ni botones de pulsar para hablar.
* **Misma identidad, voz y conocimiento:** El agente comparte identidad, instrucciones, perfil de voz, idioma y documentos de conocimiento (`.txt`, `.md` o `.pdf` consultados mediante `search_knowledge`).
* **Ejecución idéntica de herramientas y webhooks:** Las herramientas `http` y los eventos `webhook` hacia tu Server URL (`agent:assistant-request` y `agent:tool-call` firmados con HMAC-SHA256 en `x-orbitali-signature`) funcionan igual dentro del navegador.
* **Aviso de IA y controles de privacidad integrados:** Cada sesión de voz en navegador entrega de forma automática y en modo fail-closed el aviso obligatorio de identidad de IA antes del saludo o cualquier acción del agente, manteniendo el procesamiento en Europa y la retención granular configurada por tu organización.

---

## 2. Cómo las sesiones efímeras mantienen tu clave API fuera del navegador

El error de seguridad más habitual al integrar servicios de IA en un frontend web es incluir una clave API de larga duración en el código JavaScript del cliente. Cualquiera que abra las herramientas de desarrollo del navegador puede extraerla y suplantar tu cuenta.

Orbitali evita cualquier exposición de credenciales mediante una arquitectura limpia en dos pasos basada en **sesiones efímeras**:

1. **Tu backend autentica al usuario y genera la sesión:** Cuando un usuario autorizado pulsa *«Hablar con el asistente»* en tu aplicación web, el navegador llama a tu propio backend. Tu servidor —nunca el navegador— envía una petición `POST` a Orbitali con tu clave API Bearer (almacenada en un gestor de secretos o variable de entorno):

```ts
// Ejemplo de ruta en backend (Node.js / TypeScript)
// Mantiene ORBITALI_API_KEY estrictamente en el servidor
export async function createBrowserVoiceSession(agentId: string) {
  const response = await fetch(
    `https://api.orbitali.ai/public/v1/agents/${agentId}/realtime-sessions`,
    {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.ORBITALI_API_KEY}`,
      },
    },
  );

  if (!response.ok) {
    throw new Error(`Error al crear la sesión en tiempo real: ${response.status}`);
  }

  const data = (await response.json()) as { websocketUrl: string };
  return { websocketUrl: data.websocketUrl };
}
```

2. **El navegador se conecta con una `websocketUrl` de 60 segundos:** Orbitali devuelve una `websocketUrl` temporal con un token efímero que **caduca a los 60 segundos**. Tu backend entrega únicamente esa URL al navegador, que abre una sesión WebSocket de audio bidireccional directa con Orbitali.

Como la clave API principal nunca sale de tu servidor y la URL efímera caduca en 60 segundos, un token interceptado en el cliente no sirve para reconfigurar agentes, consultar historiales ni generar nuevas sesiones.

---

## 3. Transferencias entre agentes especialistas dentro de una misma sesión web

La voz en navegador no se limita a simples widgets de preguntas frecuentes con un único prompt. Si tu organización utiliza el **Workflow visual y las transferencias entre agentes de Orbitali** (disponibles en los planes Advanced y Enterprise), los traspasos entre especialistas también funcionan de forma nativa en las sesiones de voz web.

Un usuario que habla con tu recepcionista dentro de la app puede pasar de forma fluida a un agente especialista de Facturación, Citas o Soporte Técnico sin cortar el WebSocket ni obligarle a reconectar:

* **El contexto viaja con la conversación:** El agente receptor recibe un resumen conciso de lo hablado hasta ese momento junto con fragmentos recientes de la transcripción.
* **Voz dedicada y herramientas acotadas:** Cada especialista conserva su propio prompt, perfil de voz, base de conocimiento y herramientas de backend estrictamente delimitadas.
* **Enrutamiento controlado:** Se admiten hasta ocho transferencias (incluidos retornos) por sesión, y cada transición queda registrada en la línea temporal de la llamada.

---

## 4. Dónde aporta valor inmediato la voz en navegador

Los equipos utilizan las sesiones en tiempo real de Orbitali allí donde escribir frena al usuario o hacer una llamada telefónica resulta innecesario:

1. **Onboarding interactivo y triaje de soporte en SaaS:** Guía a nuevos usuarios en configuraciones complejas o diagnostica incidencias hablando directamente dentro de tu panel de producto, con acceso a tu base de conocimiento y creación de tickets.
2. **Admisión previa en clínicas y portales de servicios:** Permite que pacientes o clientes completen su recepción previa, verifiquen datos y reserven cita desde el portal web sin esperas telefónicas.
3. **Presupuestos guiados y flujos de reserva:** Combina la interfaz visual de tu aplicación con un asistente de voz conversacional que resuelve dudas y ejecuta reservas en tiempo real contra tu backend.
4. **Pruebas y validación sin operador telefónico:** Prueba prompts, saludos dinámicos, herramientas webhook y transferencias directamente en el navegador antes de asignar un número de Twilio o Telnyx, e incluso crea sesiones de prueba desde tu IDE con la herramienta `create_realtime_session` de `@orbitali/mcp`.

---

## 5. Buenas prácticas en producción para voz en navegador

Antes de publicar un botón de voz en tu aplicación web, aplica cuatro hábitos de ingeniería sencillos:

1. **Protege la creación de sesiones tras tu propia autenticación:** Genera la sesión en tiempo real únicamente después de que tu backend valide la sesión, el rol y los límites de uso del usuario actual.
2. **Solicita la sesión bajo demanda al iniciar la conversación:** Dado que la `websocketUrl` caduca a los 60 segundos, créala cuando el usuario pulse para hablar en lugar de pregenerarla al cargar la página.
3. **Mantén las respuestas webhook ligeras y verificadas:** En agentes `webhook`, valida `x-orbitali-signature` sobre el cuerpo sin modificar de la petición y devuelve solo los campos JSON compactos que el agente necesita pronunciar o utilizar.
4. **Ajusta la retención a cada flujo:** Configura ventanas independientes para metadatos, transcripciones, invocaciones de herramientas y logs de runtime —o desactiva por completo el almacenamiento de transcripciones y payloads en flujos sensibles.

---

## Lleva la voz en tiempo real allí donde ya están tus usuarios

Las mejores experiencias de voz no deberían quedarse encerradas detrás de un tono de llamada. Cuando el mismo runtime de baja latencia y privacidad desde el diseño impulsa tanto tus líneas telefónicas como tu aplicación web, tus clientes reciben ayuda inmediata en el canal que prefieran, y tu equipo de ingeniería mantiene una única arquitectura limpia.

Con **sesiones efímeras en tiempo real, aislamiento de claves en servidor, herramientas webhook unificadas y transferencias fluidas entre especialistas**, **Orbitali** lleva la voz en navegador a producción con un solo endpoint.

*¿Listo para integrar voz en tiempo real en tu aplicación web? Descubre Orbitali en [orbitali.ai](https://orbitali.ai) o escribe a nuestro equipo a `info@orbitali.ai`.*
