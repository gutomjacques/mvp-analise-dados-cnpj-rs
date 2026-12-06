# Sobrevivência de negócios abertos no Rio Grande do Sul em 2021

MVP da sprint **Análise de Dados e Boas Práticas** da pós-graduação em Ciência de Dados e Analytics (PUC-Rio).
Autor: Augusto Mozzaquatro Jacques.

O trabalho mede a proporção de empresas abertas no RS em 2021 que encerraram as atividades em até 36 meses e sua relação com três características da abertura: enquadramento como MEI (H1), atividade econômica (H2) e porte populacional do município (H3).

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `MVP_Analise_Dados_CNPJ_RS.ipynb` | Notebook principal: problema, dados, análise exploratória, decisões de pré-processamento e conclusões |
| `00_extracao_cnpj.ipynb` | Notebook auxiliar que gera os arquivos de `dados/` a partir da fonte oficial |
| `dados/cnpj_rs_coorte2021.csv.gz` | Recorte do CNPJ: matrizes do RS com início de atividade em 2021 (238.670 linhas × 18 colunas) |
| `dados/municipios_rs_ibge.csv` | População e PIB de 2021 dos 497 municípios do RS, com a ponte entre os códigos da Receita e do IBGE |
| `dados/log_extracao.csv` | Registro da extração: arquivos baixados, MD5, linhas lidas e mantidas |

## Como executar

1. Abra `MVP_Analise_Dados_CNPJ_RS.ipynb` no Google Colab.
2. Execute todas as células (**Ambiente de execução → Executar tudo**).

Os dados são lidos pela URL *raw* deste repositório, sem credenciais. A execução completa leva poucos minutos.

## Fontes

- Receita Federal do Brasil, dados abertos do CNPJ, competência 2026-11 (licença CC BY).
- IBGE, estimativas da população 2021 (SIDRA, tabela 6579) e PIB dos municípios 2021 (SIDRA, tabela 5938).

## Reprodução a partir da fonte

O notebook `00_extracao_cnpj.ipynb` baixa os arquivos da Receita e do IBGE e gera os arquivos de `dados/`. A execução leva cerca de 2 horas. A Receita mantém apenas as competências mais recentes, por isso a reprodução depende de a competência 2026-11 ainda estar disponível. A reexecução independente da extração reproduziu o recorte com o mesmo MD5:

| Arquivo | MD5 |
| --- | --- |
| `cnpj_rs_coorte2021.csv.gz` | `70a5c50fb35b1c3d295c0fd0dc941d7d` |
| `municipios_rs_ibge.csv` | `74179c924e7507b9db67e358e10ec8c5` |

## Dados pessoais

O recorte mantém apenas as colunas usadas na análise (LGPD, art. 6º, III). Razão social, endereço, contatos e sócios não são lidos. O CNPJ básico é mantido como identificador, e nenhum resultado é apresentado por empresa.
