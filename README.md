# Power BI Logística
## ANÁLISE E OTIMIZAÇÃO DE DASHBOARD LOGÍSTICO

# SOBRE O PROJETO
Este projeto consiste na revisão, correção e otimização de um Dashboard de Logística desenvolvido no Power BI.

O desafio surgiu a partir de uma situação em que uma empresa de logística recebeu um dashboard elaborado por um profissional, mas o resultado apresentava problemas de configuração, filtros incorretos, inconsistências na apresentação dos dados e escolhas inadequadas de visualização.

Diferentemente de um projeto tradicional de criação de dashboard, neste trabalho o primeiro passo foi realizar uma análise crítica do relatório existente, compreender o propósito de cada indicador e identificar o que precisava ser corrigido. 

# OBJETIVO DO PROJETO
Reestruturar o dashboard para fornecer informações confiáveis sobre o processo de entrega de produtos, permitindo que os gestores acompanhem indicadores logísticos, identifiquem possíveis problemas operacionais e avaliem o desempenho das equipes e dos canais de entrega.

O relatório deveria apresentar seis indicadores principais:
- Total de entregas no prazo por canal de entrega.
- Percentual de entregas por equipe de entrega.
- Total de entregas por mês.
- Total de entregas de produtos dos Top 5 vendedores.
- Total de entregas com atraso por cidade.
- Percentual de entregas por status de entrega. 

# PROBLEMAS IDENTIFICADOS E MELHORIAS REALIZADAS
Durante a análise do dashboard original, foram identificados problemas que comprometiam a interpretação dos indicadores e a qualidade das informações apresentada. 

## 1.TOTAL DE ENTREGAS NO PRAZO POR CANAL DE ENTREGA
**Problema identificado:** O gráfico apresentava uma inconsistência na transmissão das informações, indicando que a origem dos dados utilizada não correspondia corretamente ao indicador solicitado. 

**Correção realizada:** Revisão e alteração da fonte de dados utilizada na visualização, buscando garantir que as informações apresentadas representassem corretamente o total de entregas realizadas dentro do prazo para cada canal de entrega. 

## 2.PERCENTUAL DE ENTREGAS POR EQUIPE DE ENTREGA
**Problema identificado:** Foi utilizado um gráfico de pizza, que dificultava a comparação entre as equipes e a identificação das diferenças de participação de cada uma.

**Correção realizada:** Substituição por um gráfico de barras, permitindo comparar visualmente o percentual de entregas de cada equipe e facilitando a identificação daquelas com maior participação no volume total. 

## 3.TOTAL DE ENTREGAS POR MÊS
**Problema identificado:** A visualização apresentava informações em um nível de detalhamento excessivo, utilizando uma organização temporal que dificultava a leitura e a interpretação do indicador. 

**Coreção realizada:** Ajuste de hierarquia de datas para utilizar o nível de mês, conforme solicitado pela diretoria, simplificando a visualização e tornando a análise mensal mais objetiva. 

## 4.TOTAL DE ENTREGAS DE PRODUTOS DOS TOP 5 VENDEDORES
**Problema identificado:** O relatório não aplicava corretamente a restrição aos cinco principais vendedores. Além disso, o gráfico de rosca apresentava excesso de informações, dificultando a identificação e a comparação dos resultados. 

**Correção realizada:** Aplicação do filtro Top N para selecionar somente os cinco vendedores com maior volume de entregas. A visualização também foi reorganizada em formato de tabela, facilitando a comparação dos resultados e a identificação dos vendedores com melhor desempenho. 

## 5.TOTAL DE ENTREGAS COM ATRASO POR CIDADE
**Problema identificado:** O gráfico apresentava informações de diferentes status de entrega, quando o objetivo era analisar exclusivamente as entregas atrasadas. A quantidade de cidades também tornava a visualização excessivamente carregada. 

**Correção realizada:** Aplicação de filtro para considerar somente os registros com status de entrega "Atrasado". A visualização foi reorganizada em formato de tabela, facilitando a consulta e a comparação dos resultados por cidade. 

## 6.PERCENTUAL DE ENTREGAS POR STATUS DE ENTREGA
**Problema identificado:** Apesar de o indicador solicitar a apresentação de percentuais, o gráfico apresentava a contagem total de entregas por status, não atendendo ao objetivo da análise.

**Correção realizada:** Ajuste de agregação dos dados para apresentar a participação percentual de cada status em relação total de entregas. Dessa forma, tornou-se possível comparar a proporção de entregas antecipadas, realizadas no prazo e atrasadas. 

# FERRAMENTAS E RECUSRSOS UTILIZADOS
- Power BI: Desenvolvimento, revisão e reorganização do dashboard.
- Modelagem e configuração de dados: Revisão das fontes e dos campos utilizados nas visualizações.
- Filtros e segmentações: Aplicação de filtros para restringir as análises aos critérios solicitados.
- Filtro Top N: Identificação dos cinco vendedores com maior volume de entregas.
- Hierarquia de data: Ajuste do nível de detalhamento temporal.
- Indicadores percentuais: Configuração da apresentação dos resultados em relação ao total.
- Visualização de dados: Adequação dos gráficos e tabelas ao objetivo de cada indicador. 

# RESULTADO DO PROJETO
O resultado foi a reconstrução do dashboard, com correções nas configurações, filtros e visualizações que comprometiam a análise original.
A nova versão tornou os indicadores mais objetivos, organizados e adequados às necessidades da diretoria.

Além da correção dos problemas identificados, o projeto permitiu exercitar uma habilidade essencial na área de análise de dados: compreender o problema de negócio antes de trabalhar com os números. 

# PRINCIPAIS APRENDIZADOS
Este projeto reforçou que desenvolver um dashboard não significa apenas inserir gráficos e indicadores em uma página. 
É necessário compreender o que cada KPI representa, verificar se os dados utilizados correspondem ao objetivo da análise, configurar corretamente os filtros e escolher visualizações que facilitem a interpretação das informações. 

Um dashboard visualmente bonito, mas com filtros incorretos ou indicadores mal configurados, podem levar a decisões equivocadas.
Por isso, a qualidade de um relatório depende tanto da consistência dos dados quanto da maneira como eles são apresentados. 
