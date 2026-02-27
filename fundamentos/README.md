# Fundamentos de LLMs

Conceitos essenciais para entender como os grandes modelos de linguagem funcionam.

---

## Tópicos

### 1. Arquitetura Transformer
- Atenção (Attention) e por que ela resolve o problema de sequências longas
- Multi-Head Attention: múltiplas perspectivas em paralelo
- Positional Encoding: como o modelo sabe a ordem das palavras
- Feed-Forward Networks dentro de cada bloco

### 2. Tokenização
- O que é um token (não é uma palavra!)
- BPE (Byte Pair Encoding) — usado pelo GPT
- WordPiece — usado pelo BERT
- SentencePiece — multilingual
- Como o vocabulário é construído

### 3. Embeddings
- Word embeddings vs. contextual embeddings
- Como vetores representam significado
- Espaço vetorial e similaridade semântica

### 4. Objetivos de Treinamento
- Causal Language Modeling (CLM): prever o próximo token
- Masked Language Modeling (MLM): prever tokens mascarados
- Por que CLM gera texto e MLM representa melhor

---

## Materiais

- [ ] Resumo: "Attention Is All You Need" (Vaswani et al., 2017)
- [ ] Notebook: Implementação mínima de atenção em Python
- [ ] Visualização: Como embeddings capturam semântica
