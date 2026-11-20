# Retinopatia diabética — deep dive do TCC

Página estática com os resultados do TCC **"Além do Olhar Humano: Comparando a acurácia de diferentes ferramentas de IA na detecção de retinopatia diabética"** (Universidade Presbiteriana Mackenzie, 2026).

Compara um ConvNeXt-Small treinado para a tarefa com três LLMs multimodais de uso geral (Gemini 3 Flash, Gemini 3.5 Flash e Gemma-4-26b-a4b-it), todos avaliados no mesmo conjunto de teste de 5.270 imagens do EyePACS.

## O que tem na página

- Contexto e dados (divisão por paciente, distribuição das classes)
- Método do modelo in-house (pré-processamento Ben Graham, regressão ordinal, OptimizedRounder, TTA)
- Protocolo zero-shot dos LLMs
- Comparação global (QWK, acurácia, recall e F1 macro) e métricas por classe
- Análise dos erros e limitações

## Estrutura

```
index.html   a página inteira (HTML, CSS e JS inline, sem build)
```

## Como visualizar

Abra `index.html` no navegador, ou publique a pasta no GitHub Pages.

## Aviso

Pesquisa acadêmica. Não é um dispositivo médico e não substitui a avaliação de um profissional de saúde.
