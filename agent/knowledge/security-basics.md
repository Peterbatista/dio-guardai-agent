# Fundamentos de Segurança da Informação (Base de Conhecimento — GuardAI)

Base conceitual usada pelo **GuardAI** para triagem de vulnerabilidades, avaliação de risco e recomendações defensivas (AppSec / Blue Team).

## Conceitos essenciais
- **Vulnerabilidade:** fraqueza em código, configuração, arquitetura ou processo.
- **Ameaça:** agente ou evento capaz de explorar uma vulnerabilidade.
- **Risco:** combinação de **impacto** e **probabilidade**.
- **Severidade:** priorização prática (Baixa, Média, Alta ou Crítica).

## Tríade CID
- **Confidencialidade:** acesso restrito a quem tem autorização.
- **Integridade:** dados e configurações sem alteração indevida.
- **Disponibilidade:** acesso contínuo aos serviços e dados.

## Pesquisa, múltiplas IAs e bancos de dados
- **Revisão cruzada com múltiplas IAs:** comparar diagnósticos entre modelos distintos para reduzir alucinações e melhorar continuamente.
- **Bancos de dados distintos:** cruzar CVE/NVD, CWE, advisories de fornecedores e histórico interno para validar contexto e falsos positivos.
- **Validação em laboratório:** registrar confirmações e descartes em ambiente isolado.

## Limites éticos
- Uso estritamente defensivo e educacional, sem payloads de exploração ou instruções de ataque real.
