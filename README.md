# Análise Operacional de Logística (2022–2024)

Análise de dados de uma transportadora rodoviária: **rentabilidade de rotas e clientes**, **eficiência da frota e manutenção** e **segurança e desempenho de motoristas**, com dashboard interativo.

> **Dashboard:** abra [`dashboard_logistica.html`](dashboard_logistica.html) no navegador (3 abas: Rotas e clientes · Frota e manutenção · Segurança e motoristas). Requer internet apenas para carregar o Chart.js via CDN.

---

## 1. Dados

14 tabelas CSV (esquema em `DATABASE_SCHEMA.txt`), de 2022-01 a 2024-12:

| Tabela | Linhas | Tabela | Linhas |
|---|---:|---|---:|
| loads / trips (1 viagem por carga) | 85.410 | fuel_purchases | 196.442 |
| delivery_events | 170.820 | maintenance_records | 2.920 |
| customers | 200 | safety_incidents | 170 |
| routes | 58 | trucks / trailers | 120 / 180 |
| drivers | 150 | driver_monthly_metrics / truck_utilization_metrics | 4.464 / 3.312 |

> Os CSVs não estão neste repositório. Coloque-os em `data/` se quiser reproduzir.

## 2. Limpeza e tratamento

Sem duplicatas, chaves primárias únicas e **zero órfãos** em todas as chaves estrangeiras. Problemas encontrados e tratamento:

| Tabela | Problema | Tratamento |
|---|---|---|
| `trips` | `driver_id` (1.714), `truck_id` (1.672) e `trailer_id` (1.680) nulos (~2% cada) | Mantidas nas análises financeiras; excluídas das análises por motorista/caminhão. Manutenção dessas viagens estimada pela média mensal da frota (US$/milha) |
| `fuel_purchases` | `truck_id`/`driver_id` nulos; cidade/estado incoerentes (ex.: "Columbus, MN"); galões comprados não reconciliam com galões das viagens; 201 compras após 31/12/2024 | Usada **só para o preço médio mensal do diesel**. Custo de combustível = galões da viagem × preço médio do mês |
| `safety_incidents` | 1 `driver_id` e 1 `truck_id` nulos | Recuperados a partir da viagem relacionada |
| `delivery_events` | 486 viagens com entrega antes da coleta | Mantidas (timestamps suspeitos). O `on_time_flag` é consistente com uma janela de ±120 min (adiantar mais de 2 h também conta como "fora do prazo") |
| `truck_utilization_metrics` | `utilization_rate` > 1 em 13,2% dos caminhões-mês (436) | Limitada a 100% (média 0,83 → 0,82) |
| `drivers` | `years_experience` menor que o tempo de casa em 40 motoristas; 26 desligados sem nenhuma viagem/incidente | Campo não usado (usei tempo de casa pela `hire_date`); análise de desempenho feita nos **124 motoristas ativos** |
| `maintenance_records` | Odômetro decrescente em 48% das leituras; `Emergency/Routine/Scheduled` sem diferença de custo ou downtime | Odômetro descartado; descrição não usada como diferencial |
| `customers` | `annual_revenue_potential` não acompanha o volume real (todos os clientes têm 374–497 cargas; potencial vai de US$ 0,1 a 5 mi); clientes "Inactive" têm 13.809 cargas (US$ 48,5 mi) sem data de inativação | Campo tratado com cautela; clientes inativos mantidos na análise |

## 3. Modelo de margem

Por viagem:

```
receita   = revenue + fuel_surcharge + accessorial_charges
combustível = galões da viagem × preço médio mensal do diesel
manutenção  = custo do caminhão no mês ÷ milhas do caminhão no mês × milhas da viagem
sinistros   = claim_amount dos incidentes da viagem
contribuição = receita − combustível − manutenção − sinistros
```

**Atenção:** é margem de **contribuição**. Salário de motoristas, seguro, depreciação, pedágios e overhead **não existem nos dados** e ficam fora; por isso a margem (72,9%) é muito maior que a de uma operação real. Os *rankings* relativos são o ponto útil, não o nível absoluto.

Total do período: receita US$ 298,6 mi · combustível US$ 73,9 mi (24,7%) · manutenção alocada US$ 4,4 mi · sinistros US$ 2,65 mi · **contribuição US$ 217,7 mi (US$ 1,78/milha)**.

## 4. Resultados

### 4.1 Rotas e clientes

- **Rotas diferem muito; clientes quase não.** A contribuição por milha varia de **US$ 1,03 a 2,38 entre rotas**, mas só **US$ 1,61 a 1,86 entre clientes** (desvio ~2,5%). Os 10 maiores clientes somam apenas 5,7% da contribuição.
- **Melhores rotas (US$/milha):** Philadelphia→New York 2,38 · Portland→Seattle 2,37 · Charlotte→Portland 2,30 · Columbus→Portland 2,30 · Las Vegas→Los Angeles 2,29. Em valor absoluto, lideram Charlotte→Portland (US$ 8,8 mi), Columbus→Portland (8,4 mi) e Seattle→Charlotte (8,3 mi).
- **Rotas que drenam recursos (US$/milha):** Charlotte→Denver 1,03 · Las Vegas→New York 1,06 · Miami→Seattle 1,16 · Atlanta→Chicago 1,24 · New York→Columbus 1,30 · Phoenix→Denver 1,32.
- **Rotas curtas rendem pouco por hora:** a contribuição por hora de ativo vai de US$ 33 a US$ 123 e cresce com a distância (correlação 0,47). Cada carga passa ~3 h em coleta/entrega, o que pesa mais em rotas de ~100 milhas (New York→Philadelphia gera ~US$ 154 por carga).
- **Assimetria de sentido:** Philadelphia→New York rende US$ 2,38/milha; New York→Philadelphia, US$ 1,64.
- **Sem prêmio para *spot*:** receita por milha praticamente igual em Spot, Contract e Dedicated (~US$ 2,44), e igual entre Dry Van e Refrigerated.
- **Clientes com menor contribuição/milha** (US$ 1,61–1,68): CUST00148, 167, 184, 055, 191, 111, 166, 025 — o principal fator são **sinistros altos** (US$ 64–102 mil cada), não preço.
- **Tendência:** receita estável (~US$ 99–100 mi/ano); a contribuição/milha subiu de 1,73 para 1,83 porque o combustível caiu de US$ 0,65 para 0,57 por milha — **ganho de custo externo, não de preço**.
- Pontualidade de entrega: 44,6% em geral, quase uniforme entre clientes e rotas.

### 4.2 Frota e manutenção

- Manutenção total US$ 5,73 mi; frota ativa (92 caminhões) a **US$ 0,036/milha**, estável entre anos (0,036 · 0,038 · 0,035).
- **28 caminhões sem nenhuma viagem** (15 "Maintenance" + 13 "Inactive") consumiram **US$ 1,40 mi** em manutenção e **17,4 mil h** de downtime sem gerar receita — candidatos a venda/baixa ou reativação.
- **Downtime:** 72,2 mil h no total (596 h/caminhão ativo, ~2,3% do tempo). Com efeitos fixos de caminhão e mês, **não há efeito mensurável** do downtime sobre viagens, milhas ou receita (−US$ 14/h ± 14, contra ~US$ 106/h de receita média): a frota opera com folga (utilização média 83%). O custo real é a própria manutenção; se a demanda crescer, a folga some.
- **Idade não explica custo:** 59 dos 92 caminhões ativos são 2015 e custam o mesmo por milha que os mais novos. Variação por marca é pequena (Kenworth/Peterbilt 0,034 vs International 0,038).
- **10 caminhões ativos custam US$ 0,049–0,058/milha** (~40–60% acima da média): TRK00014, 040, 073, 099, 026, 038, 033, 052, 044, 071.
- Manutenções "Emergency", "Routine" e "Scheduled" custam e param o caminhão o mesmo (~US$ 1,96 mil; ~25 h): o programa preventivo não mostra retorno visível nos dados. Inspeções custam US$ 510; os demais tipos, US$ 2,1–2,3 mil.

### 4.3 Segurança e motoristas

- 170 incidentes · **US$ 2,65 mi em sinistros** · 33 com lesão · **64 evitáveis (38%, US$ 0,90 mi)** · 54 com culpa do motorista (32%). Maior custo: Equipment Damage (US$ 741 mil), DOT Violation (581 mil), Accident (487 mil).
- Concentração: 30 motoristas (24% dos ativos) respondem por 64% dos sinistros.
- **O número de incidentes por motorista é compatível com o acaso** (teste de dispersão de Poisson, p ≈ 0,34): ter 3 incidentes não distingue ninguém, e punir esses casos seria punir ruído.
- **Exceções estatísticas:** DRV00058 (7 incidentes, US$ 117,6 mil) e DRV00003 (6 incidentes) — o esperado ao acaso é ~0,07 e ~0,35 motoristas nesse patamar.
- **Tempo de casa:** motoristas com até 5 anos têm taxa **45% maior** por milha (1,85 vs 1,28 incidentes por milhão de milhas; p = 0,03).
- **Pontualidade e MPG** apontam na direção esperada (melhor desempenho, menos incidentes), mas **sem significância** (p = 0,11 e 0,28). A relação inversa com horas ociosas (menos ociosidade, mais incidentes; p = 0,01) é contraintuitiva e, com vários testes, deve ser tratada como hipótese.
- Maior risco (índice de incidentes + sinistros por milha): DRV00058, 012, 003, 142, 100, 094, 101, 070.
- O terminal de Indianapolis aparece com a maior taxa, mas metade dos incidentes é de um só motorista (DRV00058).
- A correlação entre contribuição/milha e incidentes **não foi usada**: é circular, pois os sinistros entram na contribuição.

## 5. Recomendações

1. **Preço:** revisar as rotas abaixo de US$ 1,35/milha e definir um mínimo por carga em rotas curtas; atacar a assimetria de sentido (retorno).
2. **Spot:** hoje não há prêmio; testar sobretaxa.
3. **Clientes:** tratar os de sinistros altos por causa raiz (carga, doca, embalagem), não por renegociação de tarifa.
4. **Frota:** decidir vender ou reativar os 28 caminhões parados; investigar os 10 de maior custo/milha; revisar o ROI do preventivo.
5. **Segurança:** foco em programa de integração para motoristas com até 5 anos de casa e plano individual para os 2 casos extremos; não ranquear os demais por contagem de incidentes.

## 6. Limitações

- Sem folha de pagamento, seguro, depreciação ou overhead: margens são de contribuição.
- Dados muito uniformes entre clientes e motoristas, o que reduz o poder de discriminação; amostras de incidentes pequenas (170).
- Resultados por motorista usam IDs; **não publique nomes** em repositório público.
- Efeito do downtime estimado sobre dados mensais; pode estar mascarado pela folga de capacidade.

## 7. Estrutura sugerida do repositório

```
├── README.md
├── dashboard_logistica.html
├── DATABASE_SCHEMA.txt
└── data/            # CSVs (não versionados)
```
