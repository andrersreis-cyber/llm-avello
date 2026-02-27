# Treinamento de LLMs

Do pre-training bruto até modelos alinhados com preferências humanas.

---

## Fases do Treinamento

### Fase 1: Pre-Training
O modelo aprende a prever o próximo token em bilhões de textos.
- Dados: Common Crawl, Wikipedia, livros, código
- Objetivo: Causal Language Modeling
- Resultado: modelo base ("base model") — sabe de tudo, mas não sabe conversar

### Fase 2: Supervised Fine-Tuning (SFT)
O modelo aprende a seguir instruções com exemplos rotulados.
- Dados: pares (instrução → resposta ideal)
- Resultado: modelo que obedece formatos e estilos

### Fase 3: Alinhamento com Preferências Humanas
- **RLHF**: Reinforcement Learning from Human Feedback
  - Treina um Reward Model com comparações humanas
  - Usa PPO para otimizar o modelo
- **DPO**: Direct Preference Optimization
  - Mais simples que RLHF, sem RL explícito
  - Usa pares (resposta preferida, resposta rejeitada) diretamente

---

## Fine-Tuning Eficiente (PEFT)

Treinar modelos grandes do zero é caro. Alternativas:

| Técnica | Como funciona | Custo |
|---------|--------------|-------|
| LoRA | Adapta matrizes de baixo rank | Muito baixo |
| QLoRA | LoRA com quantização 4-bit | Mínimo |
| Adapters | Camadas adicionais entre blocos | Baixo |
| Prompt Tuning | Otimiza apenas os tokens de prefixo | Mínimo |

---

## Experimentos Planejados

- [ ] Fine-tuning com LoRA usando HuggingFace + PEFT
- [ ] Comparação: base model vs. SFT vs. RLHF na prática
- [ ] DPO: treinar com dataset de preferências próprio
