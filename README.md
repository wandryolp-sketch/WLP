# WLP · World Liquidity Protocol

Terminal de trading em arquivo HTML único (BTC/USDT, dados da Binance, tema escuro, navegação por áreas 01–11).

## Como baixar o WLP.html completo

O arquivo único é montado a partir de 10 partes na pasta [`parts/`](parts) (divisão necessária por limite de tamanho por upload).

1. Abra **[montar.html](montar.html)** no navegador:
   `https://wandryolp-sketch.github.io/WLP/montar.html` (GitHub Pages) ou abra `montar.html` localmente.
2. A página baixa as 10 partes, verifica o tamanho exato (328.175 bytes) e oferece o download de **WLP.html**.
3. Abra o `WLP.html` baixado no navegador — é o aplicativo completo, sem instalação.

Para montar manualmente (linha de comando):

```sh
cat parts/wlp-part-01.txt parts/wlp-part-02.txt parts/wlp-part-03.txt parts/wlp-part-04.txt \
    parts/wlp-part-05.txt parts/wlp-part-06.txt parts/wlp-part-07.txt parts/wlp-part-08.txt \
    parts/wlp-part-09.txt parts/wlp-part-10.txt | tr -d '' > WLP.html
```

## Estrutura

- `parts/wlp-part-01.txt` … `parts/wlp-part-10.txt` — o código-fonte dividido em 10 partes (juntar com `\n` entre elas).
- `montar.html` — montador no navegador (baixa as partes via jsDelivr e gera o arquivo único).

## Módulos

**Adicionados (13):** Aprendizado Supervisionado · Comparação entre Versões de Estratégias · Autocorreção de Estratégias · Simulação Monte Carlo · Validação Cruzada Temporal · Orquestrador de Agentes de IA · Agente Analista de Mercado · Agente Estrategista · Agente de Previsão · Agente de Validação · Agente de Risco · Decisão por Consenso · Coordenador de Decisões.

**Melhorados (20):** Reconhecimento de Padrões Desconhecidos · Análise de Causa e Efeito · Sistema de Decisão por Confiança · Seletor Inteligente de Timeframes · Previsão de Cenários Múltiplos · Detector de Oportunidades Emergentes · Detector de Entrada Prematura · Detector de Entrada Atrasada · Seletor de Melhor Momento de Entrada · Aprendizado por Resultados · Memória de Erros e Acertos · Recalibração de Probabilidades · Detecção de Estratégias Degradadas · Otimização Automática de Parâmetros · Aprendizado por Regime de Mercado · Testes Automáticos de Hipóteses · Teste Fora da Amostra · Análise de Falsos Positivos · Análise de Falsos Negativos · Monitor de Integridade do Sistema.
