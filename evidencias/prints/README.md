# Demonstração da solução em funcionamento

Sequência de prints do notebook `notebooks/sprint4_pln_evolucao.ipynb` executado no Google Colab, na ordem de execução.

Os prints marcados com "(Colab)" são capturas da tela do Colab. Os demais mostram as saídas das mesmas células, extraídas do notebook executado (com os outputs gravados no próprio `.ipynb`).

| # | Arquivo | O que mostra |
|---|---|---|
| 01 | [`01_upload_dados_colab.png`](01_upload_dados_colab.png) | Colab: carga do cadastro `ativos_sprint2.json` (seção 2 do notebook). (Colab) |
| 02 | [`02_concordancia_nivel.png`](02_concordancia_nivel.png) | Concordância do nível de urgência com as referências da equipe: 5/8 na v1 e 8/8 na v2, com os três alertas que mudaram de nível. |
| 03 | [`03_resumos_v1_v2.png`](03_resumos_v1_v2.png) | Texto dos resumos de alerta antes (v1) e depois (v2). |
| 04 | [`04_checklist_objetivo.png`](04_checklist_objetivo.png) | Checklist automático de clareza, precisão e utilidade aplicado aos 12 resumos. |
| 05 | [`05_rouge_tokenizadores.png`](05_rouge_tokenizadores.png) | ROUGE dos resumos medido com o tokenizador padrão e com o tokenizador para português. |
| 06 | [`06_grafico_resumos.png`](06_grafico_resumos.png) | Gráfico de ROUGE e checklist, v1 x v2. |
| 07 | [`07_classificador_executando_colab.png`](07_classificador_executando_colab.png) | Colab: execução do classificador zero-shot com as três configurações de rótulos. (Colab) |
| 08 | [`08_classificador_configs.png`](08_classificador_configs.png) | Acurácia, F1-macro e erros das configurações v1, v2a e v2b. |
| 09 | [`09_config_final_limiar.png`](09_config_final_limiar.png) | Configuração escolhida e cobertura do limiar de revisão humana (14 automáticos, 1 em revisão). |
| 10 | [`10_matriz_confusao.png`](10_matriz_confusao.png) | Matrizes de confusão, v1 x v2a. |
| 11 | [`11_relatorio_v2.png`](11_relatorio_v2.png) | Relatório operacional v1 e v2 gerados. |
| 12 | [`12_precisao_relatorio.png`](12_precisao_relatorio.png) | Precisão das citações do relatório (3/7 para 11/11) e ROUGE contra a referência. |
| 13 | [`13_cenario_falha_eletrica.png`](13_cenario_falha_eletrica.png) | Demonstração: ficha do MOT-010-L4, falha elétrica (sobrecorrente de 139% de In e curto no estator). |
| 14 | [`14_cenario_falha_mecanica.png`](14_cenario_falha_mecanica.png) | Demonstração: ficha do MOT-003-L3, falha mecânica (vibração acima do normal, EVT14 enviado para revisão). |
| 15 | [`15_cenario_manutencao_planejada.png`](15_cenario_manutencao_planejada.png) | Demonstração: ficha do MOT-004-L3, manutenção planejada (sem alertas, evento preventivo). |
| 16 | [`16_painel_metricas_colab.png`](16_painel_metricas_colab.png) | Colab: painel consolidado de métricas v1 x v2. (Colab) |
| 17 | [`17_exportacao_e_conclusao_colab.png`](17_exportacao_e_conclusao_colab.png) | Colab: artefatos exportados e conclusão do notebook. (Colab) |

Os três cenários de falha pedidos no enunciado estão nos prints 13, 14 e 15.
