---
name: "estudo-priorizacao-ia"
description: "Faz estudo de priorização de IA (skills, agentes, sistemas) a partir de planilhas de rotinas de uma empresa; use para qualquer cliente ou área (financeiro, RH, jurídico, comercial etc.)."
---

# Estudo de priorização de IA (Movimento.ai)

Transforma planilhas de rotinas preenchidas pelas áreas de um cliente em um estudo que diz **o que automatizar, com qual tipo de solução e em que ordem**. Foi criado a partir de um estudo real de Financeiro, Faturamento e Contábil (anonimizado) e serve para qualquer empresa e assunto. Entrega: um Claude Doc com o estudo, uma matriz consolidada em .xlsx e uma coluna de ID devolvida nas planilhas originais.

## Quando usar
O usuário enviou uma ou mais planilhas de levantamento (rotinas, atividades, checklists por área) e pede priorização, roadmap de IA, "o que vale automatizar", assessment de processos ou "faz o estudo igual ao de outro cliente".

## Passo 0 – Entender o contexto (use AskUserQuestion se algo faltar)
Confirme: cliente e setor; áreas/planilhas incluídas; quem é o leitor (diretoria, TI, donos das áreas); se há restrição de dados sensíveis (LGPD, sigilo profissional); se o cliente já usa Claude. Se a sessão for agendada, assuma o razoável e declare as premissas.

## Passo 1 – Ler e normalizar as planilhas
1. Abra cada planilha com Python (pandas/openpyxl); liste abas, cabeçalhos e linhas. Em arquivo no computador do usuário, use device_bash quando disponível.
2. Mapeie as colunas para o esquema canônico (os nomes variam por cliente; pergunte se houver dúvida):
   - descrição da atividade/rotina
   - frequência
   - esforço atual (1–10) e/ou horas
   - relevância/criticidade (1–10)
   - sistemas e ferramentas usados
   - observações da área ("não cabe automação", "planejar com TI", "em processo de automatização")
3. Dê **ID por item**: prefixo de 2–3 letras por área + número na ordem das linhas (BIL-08, CR-21). Etapas recuadas/subitens viram `ID-NN.01`, herdam a onda do item pai e **não entram na contagem**.
4. Registre o que vier vazio, duplicado ou inconsistente (ex.: uma área com 1 item só) e leve para os próximos passos.
5. Os IDs voltam em uma coluna nova das planilhas originais (salve cópias, não sobrescreva o original) e na matriz.

## Passo 2 – Pontuar (parâmetros ajustáveis, devem ficar numa aba Metodologia)
**Valor (1–10)** = quanto vale automatizar. Combine nota de frequência, esforço atual e relevância. Nota de frequência padrão: diária 10, semanal 7, mensal 5, sob demanda 4, eventual 3, semestral/sazonal 2, anual 1. Normalize para 1–10 e documente a fórmula e os pesos usados.

**Complexidade (1–10)** = esforço e custo de automatizar por completo, a partir das conexões. Pesos padrão por tipo de conexão (soma, com teto 10):
- portal web com vários destinos (bancos, portais de clientes): 2,5
- ERP: 2,0
- portal web/governo (prefeituras, Receita, etc.): 2,0
- SaaS ou app: 1,5
- arquivo ou e-mail: 0,5
- +1 se o item grava em sistema (emissão, baixa, lançamento, pagamento, cadastro)
- +1 se exige negociação ou decisão sensível

Adapte a tabela ao setor (ex.: RH: folha, ponto, eSocial; jurídico: tribunais, DJe, gestão de prazos; comercial: CRM, propostas). Sempre mostre a tabela adaptada.

**Quadrantes:** corte de valor perto da mediana do conjunto (no estudo original 6,5, mediana 6,7); corte de complexidade 5,0. Resulta em: Quick win (valor alto, complexidade baixa), Estratégico (alto/alto), Incremental (baixo/baixo), Reavaliar (baixo valor, alta complexidade). Recalcule o corte de valor para cada cliente a partir da mediana.

**Porte de implementação (referência, validar com TI):** P ≈ 1–2 semanas, M ≈ 3–6 semanas, G ≈ 2–3 meses, GG ≈ 3–6 meses.

## Passo 3 – Classificar o tipo de solução e a onda
A complexidade mede o caminho da automação **completa**; a onda diz **por onde começar**. Um item estratégico pode entrar na Onda 1 se uma skill resolver boa parte com arquivos exportados.

- **Onda 1 – Skills no Claude (meses 1–3):** o trabalho roda sobre o que a equipe já exporta (Excel, PDF, e-mail); a skill processa e devolve arquivo, análise ou rascunho para revisão humana. Sem integração nova.
- **Onda 2 – Agentes de IA (meses 3–8):** leem e agem nos sistemas, sempre com aprovação humana antes de gravar, enviar ou baixar. Pré-requisito: acesso de leitura a ERP/sistemas e caixas de e-mail.
- **Onda 3 – Sistemas e integrações (a partir do mês 6):** só se resolvem na raiz (emissão fiscal, CNAB, integrações entre sistemas, BI). Mais caros, puxados pelos ganhos já provados.
- **Fora das ondas:** ficam como estão. Motivos padrão: a área marcou "não cabe automação"; já é rotina nativa do sistema com esforço 1–2; controle de acesso, alçada ou procuração (decisão deve continuar humana); baixo valor e eventual/anual/sazonal.

Agrupe os itens em **pacotes**: S01…Sn (skills), A01…An (agentes), X01…Xn (sistemas). Cada pacote traz: o que faz, itens (maior valor primeiro), valor médio, quick wins, porte e pré-requisito. Ordene por: diário e alto valor primeiro, e pelo que serve de base para as ondas seguintes (ex.: leitor de contratos que gera a ficha do cliente alimenta as demais). Respeite as notas das áreas (ex.: "planejar com TI" começa com o agente propondo; a baixa automática fica para a onda 3).

Critério de saída da Onda 1: cada skill tem dono na área, roda em produção por 4 semanas e o tempo economizado é medido contra o esforço informado na planilha. Cada gate só abre a onda seguinte com ganho medido e acesso garantido.

## Passo 4 – Entregáveis
**Faça o Claude Doc primeiro** (carregue a skill docs; crie o doc com título e esqueleto de seções antes de pesquisar ou processar, depois preencha 2–4 seções por chamada). Estrutura:
1. Resumo executivo (totais por onda, onde está o valor, o que trava, por que começar por skills, sequência recomendada, explicação dos IDs)
2. Escopo e método (tabela prefixo/área/planilha/itens/subitens; Valor, Complexidade, quadrantes, portes, ondas)
3. Matriz valor × complexidade (gráfico de dispersão colorido por tipo de solução; siga a skill dataviz; no Doc use gráfico vivo com os dados, não imagem)
4. Leitura por área (tabela por área × quadrante × onda, mais um parágrafo por área)
5. Roadmap em ondas (uma tabela de pacotes por onda, habilitadores e dependências)
6. Fora das ondas (motivos, quantidades, exceções que merecem conversa)
7. Habilitadores, riscos e próximos passos

**Matriz consolidada (.xlsx)**, usando a skill xlsx: abas Itens (todas as colunas + valor, complexidade, quadrante, tipo de solução, pacote, onda, porte), Pacotes, Resumo por área e Metodologia (pesos e cortes editáveis, com fórmulas vivas para recalcular).

Entregue o .xlsx pelo SendUserFile e salve na pasta do cliente quando houver pasta conectada.

## Passo 5 – Verificação (obrigatória)
- Totais batem: soma por área = total; soma por onda = total; quadrantes somam o total; subitens fora da contagem.
- Todo ID citado no texto existe na matriz; nenhum item sem onda.
- Médias de valor por pacote recalculadas em código, não à mão.
- Itens com nota alta caindo em "fora" ou "quick win" por artefato da nota são sinalizados como exceções.
- Notas e observações originais das áreas estão refletidas nas decisões.

## Riscos e ressalvas que sempre entram no estudo
- Dados sensíveis do cliente (contratos, folha, pagamentos): ambiente corporativo do Claude, sem treino com os dados, acesso por perfil, política alinhada à LGPD e a sigilos profissionais aplicáveis.
- Agentes só propõem; gravar, pagar, baixar e enviar exige aprovação humana até a Onda 3.
- Esforço e relevância são autoavaliação de cada área, com critérios diferentes: recomendar calibrar os ~20 itens de maior valor em reunião curta.
- Portes são referência e precisam de validação com TI.

## Próximos passos padrão
Validar classificação e pesos com as áreas; confirmar planilhas incompletas; escolher donos das primeiras skills e reunir 3–5 exemplos reais de cada; abrir com TI a frente de acesso de leitura aos sistemas; definir a linha de base de horas da leva 1 para medir o ganho.

## Adaptação a outros assuntos
Nada no método é específico de finanças. Para outro cliente ou tema (RH, jurídico, comercial, operações, atendimento, TI), troque: prefixos das áreas, tabela de pesos de conexão, motivos de "fora das ondas" e exemplos de pacotes. Mantenha o esquema canônico, a lógica de quadrantes, as três ondas e os entregáveis, para que estudos de clientes diferentes sejam comparáveis.

## Tom e formato
Português do Brasil, direto, sem jargão desnecessário. Cite sempre números concretos (itens, médias, IDs). Autoria: nome do consultor responsável, com a data do dia.