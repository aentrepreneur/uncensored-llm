<!-- ================================================================= -->
<!-- Development By Angel Esquivel (Automation) [UNCENSORE-LLM 2026] -->
<!-- ================================================================= -->
<!-- UNCENSORE-LLM - LLM uncensore - ram-loader y bootstrap -->

# CHANGELOG — uncensore-llm

| Campo | Contenido |
|---|---|
| Funcion | historial de versiones ejecutadas y capacidades verificadas |
| Alcance | versiones SemVer del bootloader de modelos locales, en orden descendente |
| No cubre | detalle historico por version (`docs/history/`), backlog (`docs/PENDINGS.md`) y pruebas (`docs/TESTING.md`) |
| Se actualiza cuando | una version queda verificada y etiquetada; excedente de 150 lineas a `docs/history/CHANGELOG-AAAAMM.md` |

El formato sigue [Keep a Changelog 2.0.0](https://keepachangelog.com/en/2.0.0/),
y este proyecto usa [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.3.0] - 2026-10-19

### Added
- Catalogo v4 con perfiles RAM/disco (`micro`, `lite`, `standard`, `full`), libreria unica offline `scripts/local_system.sh`, instalador por perfiles y runtime dual llama.cpp/OLLAMA.
- Entry point `system.sh` de sync/build hacia remote-lab con `--dry-run` y sin credenciales en el repositorio.

### Changed
- Los 8 scripts consumen la libreria comun; recomendacion de modelo y perfil unificada por presupuesto de RAM y disco.

## v<major> - Releases anteriores archivadas

- Detalle completo de 2.3.0: `docs/history/CHANGELOG-20261225-2.3.0.md`.
- Versiones anteriores: `docs/history/CHANGELOG-202610.md`.

<!-- End Development By Angel Esquivel (Automation) [UNCENSORE-LLM 2026] -->
