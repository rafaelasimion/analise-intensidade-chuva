# 🌧️ PLUVIO

**Chuva e balanço hídrico dos postos meteorológicos de São Paulo.**

🔗 **Site:** https://pluvio-br.vercel.app

O PLUVIO reúne em um só lugar os dados da **estação automática da ESALQ/USP** (Piracicaba) e das **estações automáticas do INMET em São Paulo**. Pelo site é possível ver a chuva diária, acumulada e horária, a intensidade (mm/h), temperatura, umidade e vento, os eventos de chuva, as máximas anuais e o balanço hídrico, além de comparar postos entre si e baixar os dados em CSV para usar no R ou no Excel.

## Propósito

O projeto começou com o intuito de analisar os dados da estação meteorológica da ESALQ, que ficam reunidos em uma única planilha com muitos anos de registros, o que dificulta a análise. Com o tempo, ele se expandiu para os demais postos meteorológicos do estado de São Paulo.

## Ajuda de IA

Este projeto contou com auxílio de ferramentas de inteligência artificial no desenvolvimento do código. 🤖

## Fontes dos dados

- Estação automática da ESALQ/USP (LEB): https://www.esalq.usp.br/departamentos/leb/automatica/pagina6.html
- INMET, dados históricos das estações automáticas: https://portal.inmet.gov.br/dadoshistoricos
- NASA POWER (estimativas por satélite, usadas só quando escolhidas): https://power.larc.nasa.gov/
- Contorno do estado de SP: IBGE, via [GeoDadosBrasil](https://github.com/cristoferluch/GeoDadosBrasil)
