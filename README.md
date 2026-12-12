# Sobrevivência de negócios abertos no Rio Grande do Sul em 2021

MVP da sprint **Análise de Dados e Boas Práticas** da pós-graduação em Ciência de Dados e Analytics (PUC-Rio).
Autor: Augusto Mozzaquatro Jacques.

**Notebook no Google Colab:** https://colab.research.google.com/drive/1yXFU1b6hCRtItsQ9VIj17dWuReOJ0t_c?usp=sharing

O trabalho mede a proporção de empresas abertas no RS em 2021 que encerraram as atividades em até 36 meses e sua relação com três características da abertura: enquadramento como MEI (H1), atividade econômica (H2) e porte populacional do município (H3). Cada linha da base é uma empresa (matriz) da coorte. O trabalho vai até a preparação dos dados e não treina modelo.

## Principais resultados

Das 236.019 empresas elegíveis, 30,0% foram baixadas em até 36 meses (39,4% quando as inaptas são incluídas).

| Hipótese | Resposta | Evidência |
| --- | --- | --- |
| **H1:** empresas MEI na abertura encerram em proporção maior | Apoiada | 33,0% contra 19,0% (razão de 1,73) |
| **H2:** o encerramento varia entre seções da CNAE, e o comércio fica acima da média | Apoiada em parte | De 12,4% a 37,0% entre seções; comércio com 31,4% contra 30,0% da coorte |
| **H3:** empresas de municípios com menos de 20 mil habitantes encerram mais | Não apoiada | 29,1% contra 30,2% (sentido oposto ao esperado) |

Os resultados descrevem associações, não causas. As limitações estão nas seções 1.2.3 e 6 do notebook.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `MVP_Analise_Dados_CNPJ_RS.ipynb` | Notebook principal: problema, dados, análise exploratória, decisões de pré-processamento e conclusões |
| `00_extracao_cnpj.ipynb` | Notebook auxiliar que gera os arquivos de `dados/` a partir da fonte oficial |
| `dados/cnpj_rs_coorte2021.csv.gz` | Recorte do CNPJ: matrizes do RS com início de atividade em 2021 (238.670 linhas × 18 colunas) |
| `dados/municipios_rs_ibge.csv` | População e PIB de 2021 dos 497 municípios do RS, com a ponte entre os códigos da Receita e do IBGE |
| `dados/log_extracao.csv` | Registro da extração: arquivos baixados, MD5, linhas lidas e mantidas |
| `dados/LEIAME` | Identificação do recorte (fonte, coorte e competência) |

## Estrutura do notebook

1. Problema e perguntas (H1 a H3, premissas, recorte e limites)
2. Fonte e significado dos dados (proveniência, dados pessoais e dicionário)
3. Ambiente e carregamento (versões, leitura pela URL *raw* e recorte de análise)
4. Análise exploratória (qualidade, estatísticas descritivas e 7 figuras com interpretação)
5. Pré-processamento e decisões (D1: definição do alvo; D2: enquadramento como MEI; D3: codificação da CNAE; divisão treino/teste e estado final)
6. Respostas e conclusão (referências e declaração de uso de IA)
7. Checklist de entrega

## Como executar

1. Abra o notebook pelo link do Colab acima, ou abra `MVP_Analise_Dados_CNPJ_RS.ipynb` no Colab a partir deste repositório.
2. Execute todas as células (**Ambiente de execução → Executar tudo**).

Os dados são lidos pela URL *raw* deste repositório, sem credenciais. A execução completa leva poucos minutos. A semente das operações aleatórias é fixa (`SEMENTE = 42`).

**Ambiente testado:** Python 3.13, pandas 2.2.3, numpy 2.4, matplotlib 3.10.0, seaborn 0.13.2, scikit-learn 1.6.1. São as bibliotecas padrão do Colab, e nenhuma instalação adicional é necessária. As versões são impressas na seção 3 do notebook.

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

## Uso de IA

O uso de IA (Claude, da Anthropic) está declarado na seção 6.2 do notebook.
