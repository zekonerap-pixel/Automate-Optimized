# Automate Optimized — plan de desarrollo

Fork no oficial de Automate de Pathoschild, bajo la licencia MIT original.
Base de trabajo: código 2.6.1, commit upstream d9a4e9a7538f610f6de0e399a49b4abb4a11d603.
La rama main contiene el desarrollo del fork; develop se mantiene como referencia upstream.

## Diagnóstico inicial

Pruebas con Automate 2.6.1, ACF 0.16.6, EMC 1.17.12 e intervalo 60:
- Máquinas alimentadas (referencia final de 60 s): aproximadamente 1.31 ms/s, 0.31 MiB/s de asignaciones.
- Máquinas vacías con prioridad: aproximadamente 75 ms/s, 55 MiB/s y 300 llamadas AttemptAutoLoad/s.
- Máquinas vacías con rutas estrictas: aproximadamente 44 ms/s, 43 MiB/s y 170 llamadas AttemptAutoLoad/s.

Los tiempos son inclusivos, incluyen parches de terceros y sobrecarga del diagnóstico.
La comparación no atribuye costes exclusivos a Automate, ACF o EMC.
No publicar los informes de partida completos en el repositorio.

## Fases

1. Aislar el motor original: misma partida de prueba sin guardar, ACF desactivado temporalmente (y dependientes si fuera necesario), EMC y demás condiciones constantes. Medir ciclos, intentos exitosos/fallidos, tiempo y asignaciones por etapa, incluyendo recargas de ubicaciones por separado.
2. Examinar DataBasedObjectMachine.SetInput y Object.AttemptAutoLoad. Evitar únicamente consultas cuya inutilidad se pueda demostrar; preservar orden de contenedores, consumo y reglas de producción.
3. Revisar MachineGroup.Automate y su omisión por MachineTypeID. Una futura integración opcional con ACF deberá distinguir rutas efectivas, filtros, reservas, calidades, ingredientes secundarios y condiciones de máquina. No interpretar un fallo de una ruta como fallo de todas las demás.
4. Reducir asignaciones temporales, medir antes y después; no conservar resultados negativos entre ciclos sin invalidación fiable de todas las dependencias relevantes (inventario, configuración, datos de recetas, estado de juego y otros mods).
5. Considerar procesamiento escalonado opcional solo después de eliminar trabajo redundante. Mantener el hilo principal, integridad de inventario y comportamiento multijugador.

## Compatibilidad y validación

- Mantener Pathoschild.Automate como UniqueID y Automate.dll, namespaces e interfaces públicas; no instalar el fork junto al original.
- Mantener la licencia MIT y atribución originales; identificar las builds modificadas como no oficiales y revisar UpdateKeys antes de distribuirlas.
- Mantener ACF 0.16.6 como referencia hasta evaluar la integración.
- No saltar máquinas personalizadas ni reglas dinámicas cuando la equivalencia no esté demostrada.
- Probar recursos preferidos presentes, ausentes con alternativa y ausentes sin alternativa; reservas, calidades, ingredientes secundarios, cambios de inventario dentro de un ciclo, cofres bloqueados, Junimo, EMC y Combine Machines.
- Repetir casos B y C con intervalo 60, medir carga sostenida y picos; registrar reinicios, recargas y cambios de configuración por separado.
- Las mejoras de rendimiento y la compatibilidad requieren compilación y prueba real en el juego. No se han aplicado aún cambios al motor.

## Compilación local

Desde la raíz del fork, con Stardew Valley y SMAPI instalados y SDK compatible con los proyectos upstream:

    dotnet build Automate/Automate.csproj

El proyecto conserva sus dependencias compartidas de Common y configuración de compilación upstream. No compilar la solución completa para instalar únicamente Automate.
