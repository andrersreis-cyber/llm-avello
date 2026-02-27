# Experimentos Práticos

Notebooks e scripts para explorar LLMs na prática, com código comentado e resultados documentados.

---

## Como Executar

Todos os notebooks são self-contained. Para configurar o ambiente:

```bash
pip install -r requirements.txt
jupyter notebook
```

---

## Experimentos

### Nível 1 — Fundamentos
- [ ] `01_tokenizacao.ipynb` — Explorar tokenizadores de diferentes modelos
- [ ] `02_embeddings_semantica.ipynb` — Visualizar espaço vetorial de embeddings
- [ ] `03_atencao_visualizacao.ipynb` — Visualizar padrões de atenção

### Nível 2 — Geração e Comportamento
- [ ] `04_temperatura_sampling.ipynb` — Como temperatura afeta a geração
- [ ] `05_in_context_learning.ipynb` — Few-shot vs. zero-shot na prática
- [ ] `06_chain_of_thought.ipynb` — CoT melhora raciocínio?

### Nível 3 — Fine-Tuning
- [ ] `07_lora_finetuning.ipynb` — Fine-tuning com LoRA em modelo pequeno
- [ ] `08_dpo_preferencias.ipynb` — DPO com dataset próprio
- [ ] `09_avaliar_modelo.ipynb` — Como avaliar qualidade do fine-tuning

---

## Modelos Usados nos Experimentos

Priorizamos modelos pequenos e open-source para rodar localmente:
- **SmolLM2** (HuggingFace) — 135M/360M/1.7B parâmetros
- **Qwen2.5** — multilingual, suporte ao português
- **Gemma 2** (Google) — bom custo-benefício
- **Llama 3.2** (Meta) — referência para fine-tuning
