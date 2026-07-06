# Kaizen Org / Evo-OS Native Genesis

Repositório central para evolução técnica do ecossistema Kaizen / VKB / Evo-OS.

## Propósito

Este repositório passa a ser a fonte versionada para:

- arquitetura do Evo-OS;
- pacotes de evolução supervisionada;
- conectores seguros;
- módulos multi-conta;
- documentação CTO;
- trilha de auditoria técnica.

## Estado inicial

O projeto local atual roda no Windows do operador e ainda não está totalmente versionado aqui. Este repositório começa como camada de controle, documentação e preparação para implantação assistida.

## Diretriz operacional

Toda evolução deve seguir o padrão:

1. diagnóstico;
2. branch ou pacote versionado;
3. backup/rollback;
4. testes;
5. validação humana quando houver risco;
6. nenhum segredo em código, log ou artefato público.

## Frentes ativas

- R11.2B — Gmail Enterprise Connect, multi-conta, somente leitura.
- R11.3 — GitHub Updater Bridge.
- R12 — Safe Self-Patcher.
- R13 — Orquestrador de agentes e memória operacional.
