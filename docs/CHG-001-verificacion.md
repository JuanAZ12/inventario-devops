# CHG-001 - Verificacion funcional de la interfaz

## Observacion de revision

Complementar las pruebas automatizadas con una
comprobacion funcional en el navegador del registro,
consulta y filtrado por stock bajo.

## Entorno de verificacion

- Ubuntu 24.04 LTS.
- Servidor local: http://127.0.0.1:3000.
- Pull request: #2.
- Commit comprobado: aec3a4f.

## Resultados obtenidos

| Prueba | Resultado |
|---|---|
| Registrar Router con stock 2 | Correcto |
| Registrar Monitor con stock 10 | Correcto |
| Consultar todos los equipos | Router y Monitor visibles |
| Activar stock bajo con umbral 3 | Solo Router visible |
| Excluir Monitor del listado filtrado | Correcto |

## Conclusion

La comprobacion funcional confirma los requisitos
RF-01, RF-02 y RF-03 para los casos ejecutados.
No se requirieron cambios en el codigo funcional.
Las capturas se adjuntan al expediente de evidencias.

La aprobacion final queda pendiente de la revision
del nuevo commit por el revisor autorizado.
