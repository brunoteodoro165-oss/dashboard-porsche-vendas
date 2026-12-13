# Dashboard de Vendas Porsche

Dashboard interativa em HTML (arquivo único, sem dependências externas) construída a partir da planilha sanitizada de 100 vendas da Porsche do desafio **"Criando uma Dashboard da Porsche com Agentes de IA"** da DIO.

**Dashboard publicada:** https://brunoteodoro165-oss.github.io/dashboard-porsche-vendas/

![Dashboard com filtro Família = 911 aplicado: 23 vendas e US$ 4.272.700 de receita](screenshot.png)

*Print da dashboard publicada, com o filtro Família = 911 aplicado: 23 das 100 vendas, receita de US$ 4.272.700.*


## As perguntas de negócio

Em vez de encher a tela de gráficos, escolhi três perguntas que sustentam decisão — mais um alerta operacional:

1. **Quais famílias geram a receita — e é volume ou ticket?**
   Os 40 modelos da base foram agrupados em 6 famílias (911, Taycan, Cayenne, Panamera, Macan e 718), porque modelo a modelo quase tudo teria apenas 2–4 vendas. A família **911 lidera com 23 vendas e US$ 4.272.700 (33,3% da receita)**, com ticket médio de US$ 185.770 — ou seja, ela ganha em volume *e* em preço.

2. **Onde o dinheiro se concentra?**
   Receita por estado, porque são 79 cidades para 100 vendas (cidade continua disponível como filtro). **Texas lidera em receita (US$ 2.023.401 em 14 vendas)** mesmo com menos vendas que a **Califórnia (US$ 1.973.350 em 16)** — o ticket texano é maior. Juntos, os dois estados concentram 31,2% da receita: perder um deles pesa mais que ganhar vários mercados pequenos.

3. **Como o cliente paga — e quem paga mais caro?**
   **Transferência wire concentra 26 vendas e US$ 3.979.450 (31,0% da receita).** O maior ticket médio é do pagamento em **cripto (US$ 180.500)**, mas são só 6 vendas — método raro com ticket alto não é necessariamente tendência.

**Alerta operacional:** só **41 das 100 vendas estão entregues**; 52 estão em andamento (US$ 7.123.750 ainda não concluídos) e **7 foram canceladas (US$ 625.250)**. Venda registrada não é venda concluída, e é esse funil que mostra onde a operação trava.

### Indicadores de topo

- 100 vendas · receita registrada de **US$ 12.827.801** · ticket médio de **US$ 128.278** · mediana de US$ 114.825 · 41% entregues.
- Todos os indicadores e gráficos recalculam com os filtros: família, modelo, estado, cidade, ano do modelo, método de pagamento e status da entrega.

## Tratamento da base

A planilha trazia cada campo em duas versões: o dado cru e o sanitizado. Antes de gerar a dashboard:

- Usei **somente as colunas sanitizadas** (`PorscheModelSanitized`, `ModelYearSanitized`, `SalesPriceSanitized`, `PayMethodSanitized`, `CitySanitized`, `StateSanitized`, `DeliveryStatusSanitized`, `VehicleMileageSanitized`, `SaleDateSanitized`).
- **Removi `customer_name` e `salesperson`** — nenhum nome de cliente ou vendedor entrou no HTML, porque a base vai embutida na página pública.
- Converti **preço e ano para número** (o preço cru vinha em formatos como `$121k`, `235000 USD` e `USD 112.750`).
- **24 datas estavam `INVALID`** (ex.: 30 de fevereiro, 31 de abril). Em vez de inventar uma data, deixei essas vendas fora de qualquer análise temporal — por isso a dashboard não tem gráfico de evolução no tempo.
- Agrupei os 40 modelos em **6 famílias** para a leitura de portfólio, mantendo o ranking dos 10 modelos por receita no fim da página.
- A receita exibida é a **receita registrada** (inclui canceladas quando estão no recorte, com o valor cancelado explicitado no alerta operacional). O filtro de status permite excluí-las.
- O resultado do tratamento está em [`dados-sanitizados.csv`](dados-sanitizados.csv), para conferência.

## O prompt que gerou a dashboard

Usei o caminho do **agente de IA** (não o ChatGPT com Canvas): anexei a planilha e pedi a análise antes do código, para a dashboard nascer das perguntas e não de gráficos aleatórios.

> Tenho uma planilha com 100 vendas da Porsche, com modelo, cidade, estado, ano, preço e método de pagamento — cada campo em versão crua e sanitizada. Primeiro analise só as colunas sanitizadas e me diga o que os dados sustentam: quantos modelos, cidades e estados existem, quantas datas estão inválidas e onde a receita se concentra. Depois proponha três perguntas de negócio que valham uma dashboard. Só então gere uma dashboard em HTML de arquivo único, sem dependências externas, com indicadores de topo (vendas, receita, ticket médio, % entregues), filtros de família, modelo, estado, cidade, ano, pagamento e status, um gráfico por pergunta com uma frase de interpretação que recalcula com os filtros, visual escuro com vermelho como cor de destaque e layout responsivo. Nenhum nome de cliente ou vendedor pode entrar no HTML.

### O que mudou até a versão final

- A primeira leitura era por **modelo**; com 40 modelos e 2–4 vendas cada, o gráfico virou ruído — troquei por **família**, com o ranking de modelos como detalhe.
- O recorte geográfico inicial era **cidade**; com 79 cidades para 100 vendas, mudei o gráfico para **estado** e mantive cidade só como filtro.
- Acrescentei o **alerta de entregas** ao perceber que só 41% das vendas estavam entregues — a receita sozinha escondia o gargalo.
- A receita passou a ser rotulada como **"registrada"**, com o valor cancelado explicitado, para não vender cancelamento como faturamento.

## Como rodar

Abra o `index.html` em qualquer navegador — não precisa de servidor nem de internet. Para publicar, basta ativar o GitHub Pages na branch principal deste repositório.

## Arquivos

- `index.html` — a dashboard completa (dados embutidos, CSS e JavaScript no mesmo arquivo).
- `dados-sanitizados.csv` — as 100 vendas após o tratamento, sem dados pessoais.
- `README.md` — este arquivo.
- `screenshot.png` — print da dashboard com filtro aplicado.
