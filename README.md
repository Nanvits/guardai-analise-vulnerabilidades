# GuardAI — Análise de Vulnerabilidades e AppSec

Este projeto adapta o framework `dio-agent` para atuar como um assistente defensivo e educativo focado em **AppSec** e **análise de vulnerabilidades** (desafio GuardAI da DIO).

## Especialização do Agente
- Foco em cibersegurança defensiva, sem fornecer exploits prontos ou respostas copiadas.
- Solicita sempre o contexto do ambiente (exposição, ativos críticos, permissões e autorização) antes de sugerir comandos ou alterações.
- Avalia **impacto**, **probabilidade** e **severidade** de forma estruturada e apoia o mapeamento defensivo (como **MITRE ATT&CK**) e a Tríade CID (Confidencialidade, Integridade e Disponibilidade).

## Estrutura do Repositório
- Os ficheiros do projeto encontram-se em `Nova pasta/dio-agent-main/dio-agent-main/`, incluindo:
  - `agent/knowledge/security-basics.md` — Fundamentos de segurança da informação (vulnerabilidade, ameaça, risco, tríade CID e boas práticas defensivas).
  - `agent/persona.md` — Diretrizes de postura defensiva e avaliação de risco.
  - `skills/vulnerability-analysis/SKILL.md` e `skills/vulnerability-analysis/README.md` — Nova skill de análise de vulnerabilidades.

## Como Executar
1. Acede à pasta raiz do projeto no terminal (`dio-agent-main`).
2. Executa o agente com o comando `hermes` para analisar código (por exemplo, um `app.py` de laboratório com SQL Injection e a respetiva versão com consulta parametrizada) ou cenários de infraestrutura.
