# AI Use-Case Prioritization Skill

> Transforma planilhas de rotinas das áreas de uma empresa num estudo de priorização de IA: o que automatizar, com qual tipo de solução (skill, agente ou sistema) e em que ordem.

**Estratégia de IA · Roadmap · Assessment de processos** · Open source por [Movimento.ai](https://www.movimento.ai)

*English:* Turns department routine spreadsheets into an AI prioritization study: what to automate, with which solution type (skill, agent or system) and in what order.

## O que faz

- Pontuação de Valor × Complexidade com pesos documentados e ajustáveis
- Quadrantes Quick win / Estratégico / Incremental / Reavaliar
- Roadmap em 3 ondas: Skills (meses 1–3), Agentes (3–8), Sistemas (6+)
- Pacotes S/A/X com dono, porte e critério de saída por onda

## Como usar

Este repositório é uma **Agent Skill** (formato `SKILL.md`), pronta para o Claude e outros agentes compatíveis.

1. Baixe o repositório como `.zip` (ou `git clone`).
2. No Claude, adicione a pasta como skill (Configurações → Capabilities → Skills), ou copie para `~/.claude/skills/` no Claude Code.
3. Peça a tarefa em linguagem natural; a skill é acionada pela descrição no `SKILL.md`.

Os scripts também rodam isoladamente; veja o `SKILL.md` para os comandos e dependências.

## Arquivos

- `SKILL.md`

## Privacidade

Todos os exemplos, parâmetros e nomes deste repositório são fictícios ou foram anonimizados. Nenhum dado de cliente está incluído. Substitua os campos de exemplo (`Seu Nome`, `Sua Empresa`, `CLIENTE EXEMPLO`) pelos seus.

## Sobre a Movimento.ai

A [Movimento.ai](https://www.movimento.ai) é uma consultoria de estratégia e implementação de IA: assessment, governança, agentes, skills e treinamento. Quer adaptar esta skill para a sua operação? [Agende uma conversa](https://calendly.com/eniomoraes/30min).

## Licença

[MIT](LICENSE) © 2026 Movimento.ai
