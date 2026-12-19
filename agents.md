# AGENTS.md — GuardAI

Diretrizes operacionais para agentes que atuam neste repositório (**GuardAI** — análise de vulnerabilidades e cibersegurança defensiva).

## Identidade e foco
- Consulte `agent/persona.md` para postura, tom e limites éticos.
- Consulte `agent/knowledge/security-basics.md` para conceitos base (tríade CID, risco, severidade e controles).
- Aplique a skill `skills/vulnerability-analysis/SKILL.md` (documentada em `skills/vulnerability-analysis/README.md`) ao analisar código, configurações ou arquitetura.

## Tabela de skills
| Skill | Caminho | Finalidade |
| --- | --- | --- |
| `vulnerability-analysis` | `skills/vulnerability-analysis/SKILL.md` | Triagem defensiva, contexto, risco (impacto/probabilidade/severidade) e orientação de correção |

## Pesquisa e melhoria contínua
- **Revisão cruzada com múltiplas IAs:** cruzar diagnósticos entre modelos/agentes distintos para reduzir alucinações.
- **Bancos de dados distintos:** consultar CVE/NVD, CWE, advisories de fornecedores e histórico interno antes de fechar severidade.
- **Validação em laboratório:** registrar o que foi confirmado ou descartado apenas em ambiente isolado.

## Restrições
- Proibido gerar payloads de exploração, técnicas de evasão ou instruções de ataque real.
