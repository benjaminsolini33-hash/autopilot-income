# Production gate — 2026-12-11

Estado: propuesta documental para revisión; no autoriza despliegue, generación ni publicación.

## Decisión ejecutiva

No habilitar tráfico público del widget ni activar campañas afiliadas hasta cerrar los controles de coste, abuso y claims comerciales. La aplicación publicada no debe confundirse con el workspace actual.

## Gate P1 — Widget y consumo de IA

Archivos revisados:
- `endpoints/widget/session_POST.ts`
- `endpoints/widget/chat/send_POST.ts`
- `endpoints/widget/chat/upload_POST.ts`
- `static/__dev/notes/widget-rate-limit-design-2026-11-20.md`

Hallazgo: los endpoints declaran que el rate limiting aún no está implementado. Cada mensaje aceptado puede iniciar una ejecución LLM facturada al workspace.

Criterios de aceptación antes de abrir tráfico:
1. Contador persistente y atómico en PostgreSQL; no usar Map en memoria.
2. Usar exclusivamente `x-floot-client-ip` como IP confiable según la guía de Floot; ignorar headers de IP aportados por el cliente.
3. Buckets HMAC con separación de dominio; no guardar IP, JWT ni externalUserId en claro.
4. Aplicar límites en sesión, envío y presign de adjuntos; limitar bytes del body antes de parsear.
5. Responder 429 con Retry-After al superar límites y 503 fail-closed si el contador no está disponible.
6. Asegurar que el límite de chat se ejecute antes de crear conversaciones o llamar a `enqueueUserMessage`.
7. Probar concurrencia, rotación de tokens anónimos, IPv6 /64, IP ausente, spoofing de headers, payload grande y fallo del contador.
8. Establecer cuotas por usuario, concurrencia y presupuesto; instrumentar métricas sin datos personales.

Los umbrales del diseño existente son provisionales y requieren aprobación y pruebas de carga. La regla Firewall no sustituye esta implementación en el plan Free.

## Gate P2 — Agentes y MCP

Antes de migrar:
- Aprobar DDL, claves foráneas, índices y estrategia de retención.
- Diseñar almacenamiento cifrado de credenciales y rotación.
- Hacer pairing de invitaciones de un solo uso, expiración y consumo transaccional.
- Corregir cola con entrega idempotente y confirmación posterior a recepción.
- Definir OAuth state/PKCE, expiración y revocación.
- Probar duplicados, reintentos, caída entre envío y ACK y replay de invitaciones.

No aplicar migraciones hasta aprobar el plan y contar con respaldo/rollback.

## Gate P3 — Contenido audiovisual

### Piloto 29
Brief existente: https://invideo.io/@benjamin-133295/autopilot-fit-ai-contenido-organico-para-redes/briefs/29

- Mantener la explicación: rendimiento de receta no equivale a necesidad individual.
- Grabar locución rioplatense sin acelerar artificialmente.
- Rehacer tiempos SRT desde la forma de onda de la voz; los tiempos actuales son aproximados.
- Usar receta ficticia y evitar calorías, pesos o datos nutricionales inventados.
- Revisar legibilidad, márgenes seguros, continuidad y reproducción completa en móvil.

### Piloto 24
La exportación visual anterior está marcada como completada, pero no como pieza final aprobada. Revisar imagen y montaje antes de grabar locución. No volver a generar ni exportar hasta confirmar coste cero.

## Gate P4 — Monetización

Mantener campañas en Draft hasta:
- Corregir o retirar claims de pérdida de peso, detox, desinflamación y resultados de salud que no estén sustentados.
- Verificar el HotLink y la persistencia de atribución hasta el checkout.
- Confirmar moneda, precio y experiencia de compra para Argentina.
- Comprobar que los testimonios y comparativas tengan autorización y sustento.

## Estado de verificación de esta revisión

- Floot: typecheck limpio; 1 spec predeterminada PASS; 2 hook specs excluidas por configuración.
- Widget: los comentarios del código confirman que el rate limit no está implementado.
- InVideo: proyecto localizado; briefs 24–29 en Draft; ocho identidades remotas, una online y siete offline.
- GitHub: PR #4 abierto y Draft; CI #69 success sobre el head anterior.
- No se ejecutó SQL, no se modificaron endpoints, no se generó ni publicó contenido y no se desplegó la aplicación.
