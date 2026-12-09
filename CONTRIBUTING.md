# Cómo contribuir

Puedes proponer cambios abriendo un issue o un PR. Si quieres unirte al equipo, abre un issue con la etiqueta `quiero-unirme`.

## 💡 Formas de ayudar

- Mejorar el perfil de OrcaSlicer (carpeta `docs/`)
- Proponer ideas nuevas de funcionamiento (cola, avisos, límites por usuario...)
- Avisar de errores o mejorar la documentación

## Preparar el entorno

```
git clone https://github.com/CoreDumped-ETSISI/print-bridge
cd print-bridge
pip install requests
```

Para probar el script con la impresora tienes que estar en la red Wi-Fi donde está (`http://creality.local`). Si solo vas a tocar el perfil de OrcaSlicer o la documentación, no necesitas nada más.

## ✋ Elegir una tarea

1. Mira los issues abiertos. `good first issue` y `help wanted` son los mejores para empezar.
2. **Comenta en el issue** que lo coges, para que nadie más trabaje en lo mismo.
3. Si tu idea no tiene issue, ábrelo antes de empezar.

## 🌿 Ramas y commits

- `main` siempre funciona y está protegida: no se sube nada directamente.
- Trabaja en una rama propia: `feat/…`, `fix/…` o `docs/…`.
- Commits con [Conventional Commits](https://www.conventionalcommits.org/es/):

```
feat: añade cola de impresión
fix: corrige timeout al subir archivos
docs: actualiza el perfil de OrcaSlicer
```

## 🔀 Abrir un PR

1. Sube tu rama y abre un PR hacia `main`, rellenando la plantilla.
2. El responsable del proyecto lo revisa y puede pedirte cambios antes de aceptarlo.
3. Si tocas el perfil de OrcaSlicer, explica qué cambias y por qué, y pruébalo con una impresión antes. Afecta a todos los miembros.

## ✅ Tests y linter

Por ahora el proyecto no tiene tests ni linter. Si añades alguno, documenta aquí cómo ejecutarlo.

## Dónde preguntar

En el canal de Whatsapp official.