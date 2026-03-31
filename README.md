---
title: obsidian-job-tracker
tags:
  - claude-code
  - slash-commands
  - obsidian
---

# obsidian-job-tracker

Slash commands para Claude Code que ayudan a trackear tu búsqueda laboral guardando información estructurada en una vault de Obsidian.

## Descripción

Este proyecto provee un conjunto de slash commands que podés usar en Claude Code para registrar y gestionar tu proceso de búsqueda de trabajo. Cada comando genera o actualiza notas en Obsidian con información relevante: ofertas aplicadas, entrevistas agendadas, seguimiento de estado, y más.

## Requisitos

- [Claude Code](https://claude.ai/code) instalado y configurado
- [Obsidian](https://obsidian.md/) con una vault activa
- Variable de entorno `OBSIDIAN_VAULT_PATH` apuntando a tu vault (o configurar la ruta en cada comando)

## Instalación

1. Clona o descargá este repositorio:
   ```bash
   git clone https://github.com/tu-usuario/obsidian-job-tracker
   ```

2. Copiá los archivos de `commands/` a tu carpeta de skills de Claude Code:
   ```bash
   cp commands/*.md ~/.claude/commands/
   ```

3. Reiniciá Claude Code para que detecte los nuevos comandos.

## Comandos disponibles

| Comando | Archivo | Descripción |
|---|---|---|
| `/track-job` | `commands/track-job.md` | Registra una nueva oferta laboral encontrada |
| `/interview` | `commands/interview.md` | Carga información de una entrevista |
| `/apply-job` | `commands/apply-job.md` | Marca una posición como aplicada y guarda detalles |
