# Alinhamento de LLMs

Como garantir que modelos poderosos se comportem de forma útil, segura e honesta.

---

## O Problema do Alinhamento

Um LLM treinado apenas para prever tokens pode:
- Gerar conteúdo prejudicial
- Mentir de forma convincente
- Otimizar métricas erradas ("reward hacking")
- Se comportar diferente em avaliação vs. produção

---

## Técnicas de Alinhamento

### RLHF (Reinforcement Learning from Human Feedback)
1. Coletamos comparações: "qual resposta é melhor?"
2. Treinamos um Reward Model com essas comparações
3. Usamos PPO para que o LLM maximize esse reward
4. Resultado: modelo que humanos preferem

### DPO (Direct Preference Optimization)
- Elimina o Reward Model explícito
- Treina diretamente em pares (preferida, rejeitada)
- Matematicamente equivalente ao RLHF sob certas condições
- Mais estável e simples de implementar

### Constitutional AI (Anthropic)
- O modelo critica e revisa suas próprias respostas
- Usa um conjunto de princípios ("constituição")
- Reduz dependência de feedback humano direto

---

## Comportamentos Emergentes

Com escala suficiente, modelos desenvolvem capacidades não explicitamente treinadas:
- Raciocínio em cadeia (chain-of-thought)
- Aprendizado em contexto (in-context learning)
- Seguir instruções complexas

**Questão de pesquisa**: Esses comportamentos são realmente "emergentes" ou apenas difíceis de detectar em escala menor?

---

## Interpretabilidade Mecanística

Entender *o que* os neurônios e atenções realmente fazem:
- Superposição de features
- Circuitos (circuits) dentro do modelo
- Probing classifiers

---

## Papers Essenciais

- [ ] "Training language models to follow instructions with human feedback" (InstructGPT)
- [ ] "Direct Preference Optimization" (Rafailov et al., 2023)
- [ ] "Constitutional AI" (Anthropic, 2022)
- [ ] "Towards Monosemanticity" (Anthropic, 2023)
