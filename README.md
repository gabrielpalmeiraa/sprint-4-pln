# Challenge FIAP · Forzy | Sprint 4: Documentação Final da Solução de PLN

Processamento de Linguagem Natural aplicado ao digital twin de monitoramento e manutenção preditiva de motores elétricos industriais.

**Integrantes:** Gabriel Palmeira (RM 563522) e Mayara Mota (RM 563887) | Turma 2TIAPY

**Demonstração da solução em funcionamento:** sequência de prints em [`evidencias/prints/`](evidencias/prints/), cobrindo a execução no Colab, as métricas v1 x v2 e os três cenários de falha (elétrica, mecânica e manutenção planejada).

**Documento final:** [`docs/Sprint4_Documentacao_Final_PLN.pdf`](docs/Sprint4_Documentacao_Final_PLN.pdf)

---

## O que está neste repositório

| Pasta | Conteúdo |
|---|---|
| `docs/` | Documento final (PDF) estruturado nos quatro entregáveis da Sprint 4 |
| `notebooks/` | Notebooks das Sprints 1, 2 e 3 com as saídas originais e notas "Revisão Sprint 4", e o notebook da Sprint 4 executado |
| `dados/` | `ativos_sprint2.json`, cadastro dos 10 motores usado pelas Sprints 3 e 4 |
| `evidencias/` | Métricas exportadas, painel v1 x v2, figuras, relatório operacional v2 e fichas dos cenários de falha |
| `evidencias/prints/` | Sequência de prints da solução em funcionamento (demonstração da entrega) |

## Resumo dos resultados (v1 = Sprint 3, v2 = Sprint 4)

| Módulo | Métrica | v1 (Sprint 3) | v2 (Sprint 4) |
|---|---|---|---|
| Resumos de alerta | Concordância de nível com a equipe | 5/8 | 8/8 |
| Resumos de alerta | ROUGE-L (tokenizador PT) | 0,456 | 0,565 |
| Resumos de alerta | Checklist objetivo | 40,5% | 100% |
| Classificador de eventos | Acurácia / F1-macro (15 eventos) | 73,3% / 0,720 | 100% / 1,000 |
| Relatório operacional | Citações de eventos corretas | 3/7 | 11/11 |
| Relatório operacional | ROUGE-L contra a referência manual | 0,352 | 0,199 |
| Busca semântica (Sprint 2) | Precision@3 / Recall@3 / MRR | 0,333 / 0,583 / 0,500 | sem alteração |

O resultado de 100% do classificador foi obtido nos mesmos 15 eventos usados para comparar as configurações e é otimista; a queda do ROUGE do relatório é explicada na Seção 2.6 do documento.

O pipeline RAG e o assistente conversacional do escopo original não foram implementados. O motivo e a proposta para implementá-los estão nas Seções 4 e 5 do documento final.

## Como executar

### Notebook da Sprint 4 (recomendado, não precisa de GPU)

1. Abra o [Google Colab](https://colab.research.google.com) e faça upload de `notebooks/sprint4_pln_evolucao.ipynb` (Arquivo > Fazer upload de notebook).
2. No painel de arquivos do Colab (ícone de pasta), envie `dados/ativos_sprint2.json` para a raiz da sessão. Se esquecer, a célula da seção 2 abre o seletor de upload.
3. Ambiente de execução > Executar tudo. A primeira execução baixa o modelo `MoritzLaurer/mDeBERTa-v3-base-mnli-xnli` (cerca de 560 MB) do Hugging Face.
4. Os artefatos são gravados em `forzy_pln/sprint4/` dentro da sessão.

### Execução local (opcional)

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install jupyter pandas matplotlib scikit-learn rouge-score transformers torch sentencepiece
cp dados/ativos_sprint2.json notebooks/
cd notebooks
jupyter notebook sprint4_pln_evolucao.ipynb
```

Remova a primeira célula de código (`!pip install ...`) se já tiver instalado as dependências.

### Notebooks das Sprints 1 a 3

Estão com as saídas originais visíveis e não precisam ser reexecutados para leitura. Para reexecutar:

- **Sprint 1**: roda sozinho no Colab e gera `corpus_ativo_forzy.json` e `glossario_ptEN.json`.
- **Sprint 2**: precisa dos dois arquivos da Sprint 1 na raiz do Colab e pede a montagem do Google Drive na seção 2.
- **Sprint 3**: precisa de `ativos_sprint2.json` na raiz do Colab.

## Melhorias da Sprint 4

| # | Melhoria | Evidência |
|---|----------|-----------|
| M1 | Regra de nível de alerta por grandeza física (temperatura em K, vibração relativa com teto ISO 10816-3, corrente pelo fator de serviço e relé) | Seção 3.2 do notebook |
| M2 | Templates em português técnico correto e checklist objetivo automatizado | Seções 3.3 e 3.4 |
| M3 | ROUGE com tokenizador que preserva acentuação | Seção 3.5 |
| M4 | Classificador zero-shot com rótulos descritivos e limiar de revisão humana | Seção 4 |
| M5 | Relatório operacional com precisão factual medida e cronologia por ativo | Seção 5 |
| M6 | Ficha integrada por ativo, demonstrada em três cenários de falha | Seção 6 |
