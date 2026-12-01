# Roteiro do vídeo demonstrativo (3 a 5 minutos)

Gravar a tela com o notebook `sprint4_pln_evolucao.ipynb` já executado no Colab (saídas visíveis) e o PDF aberto em outra aba. Subir no YouTube como **não listado** e colar o link no README e na capa do PDF.

| Tempo | Tela | O que falar |
|---|---|---|
| 0:00 a 0:25 | Capa do PDF | "Somos Gabriel e Mayara. Esta é a documentação final da trilha de PLN do Challenge Forzy, um digital twin para manutenção preditiva de motores elétricos. A Sprint 4 não pedia código novo, então fizemos uma revisão crítica da Sprint 3, medimos os problemas e corrigimos cada um com antes e depois." |
| 0:25 a 0:50 | Resumo executivo (tabela) | Passar pela tabela v1 x v2. Deixar claro: "O RAG e o assistente conversacional não foram implementados, e explicamos o porquê na Seção 4." |
| 0:50 a 1:40 | Notebook, seção 3.2 (tabela de níveis e concordância) | "A regra antiga mandava parar o motor com vibração de 4,2 mm/s e deixava uma corrente de 139% da nominal como moderada. Trocamos por um critério por grandeza: temperatura em kelvin, vibração relativa ao baseline com teto da ISO 10816-3 e corrente pelo relé de sobrecarga. A concordância com o nosso julgamento manual foi de 5 para 8 em 8." |
| 1:40 a 2:10 | Seção 3.3 (comparativo de resumos) | Ler em voz alta um par v1/v2 (ALR011). Apontar "nas últimas 1 horas" e "4.2mm/s" na v1. |
| 2:10 a 2:35 | Seção 3.5 (exemplo do tokenizador) | "Descobrimos que o ROUGE padrão quebra palavras acentuadas: vibração vira 'vibra' e 'o'. Recalculamos com um tokenizador para português." |
| 2:35 a 3:15 | Seção 4 (tabela das configurações e matriz de confusão) | Mostrar acurácia v1 x configuração final e explicar os rótulos descritivos. Citar a ressalva: avaliado nos mesmos 15 eventos. |
| 3:15 a 3:45 | Seção 5 (precisão factual do relatório) | "O relatório antigo dizia que houve 7 manutenções corretivas; só 3 eram. Agora ele só conta eventos com confiança acima de 0,5 e manda o resto para revisão humana." Comentar a queda do ROUGE do relatório. |
| 3:45 a 4:30 | Seção 6 (três fichas) | Mostrar a ficha do MOT-010-L4 (falha elétrica), do MOT-003-L3 (mecânica) e do MOT-004-L3 (manutenção planejada). |
| 4:30 a 5:00 | Seção 5 do PDF (propostas) | "Próximos passos: RAG com busca híbrida sobre o índice da Sprint 2, classificador ajustado com dados reais e integração dos resumos ao painel do digital twin." |
