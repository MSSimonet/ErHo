# Permisos, consentimiento y privacidad

**Actualizado:** 2026-12-16, con el nuevo enfoque ([DEC-0010](../docs/decisiones/DEC-0010-enfoque-persona-mayor-independiente.md)). Es una propuesta de diseño: nada está construido.

## La regla

La persona mayor es la dueña de su información. Ella decide qué comparte, con quién, para qué y hasta cuándo. Ser familiar no da acceso a nada.

## Permisos temporales, por tarea

Es la forma principal de dar acceso en ErHo (ver ErHo ayuda en [Las partes de ErHo](../docs/modulos.md)):

1. La persona mayor pide ayuda para **una tarea concreta** (por ejemplo, sacar un turno).
2. Elige **a quién** se la pide.
3. Elige **qué puede ver** esa persona: solo lo necesario para esa tarea.
4. El permiso tiene **fecha de fin** y **se termina solo** cuando la tarea está hecha o vence el plazo.
5. Queda **anotado** qué se hizo y quién lo hizo.
6. Ella puede **cortarlo antes** con un botón, sin dar explicaciones.

No habrá permisos permanentes por defecto. Un permiso más largo (por ejemplo, para que un hijo vea la agenda) también tiene que ser explícito, con fecha de fin y revocable.

## Lista de permisos

ErHo seguridad muestra en un solo lugar quién tiene permiso, para qué y hasta cuándo, con un botón para cortarlo.

## Requisitos

- Permisos explícitos, fáciles de entender y para algo concreto.
- Separar ver, crear, cambiar y administrar.
- Finalidad y fecha de fin siempre visibles.
- Nada permitido por defecto; lo mínimo necesario.
- Revocar en cualquier momento.
- Registro de los cambios importantes, sin guardar contenido privado de más.
- Protección contra que alguien se dé más permisos de los que tiene.

## Reglas técnicas futuras

Todo permiso se comprueba en el servidor; la pantalla no es una protección. Los permisos se vuelven a comprobar cuando cambian o vencen.

## Ley de cada país

España (RGPD y normas nacionales) y Argentina (Ley 25.326 y normas complementarias) se analizan por separado. Este documento no es asesoramiento legal.

## Casos que necesitan una decisión aparte

Representación legal, apoyos para decidir, capacidad que cambia, conflictos familiares, acceso de emergencia, fallecimiento y ejercicio de derechos. No se resolverán con excepciones técnicas improvisadas.
