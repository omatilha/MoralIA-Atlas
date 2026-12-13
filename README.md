# MoralIA-Atlas

Dados e páginas de consulta da dissertação de mestrado de Adriano Matilha (UNESP, Câmpus de Tupã, 2026): como oito grandes modelos de linguagem respondem a dilemas morais do mundo rural brasileiro e o que fazem quando o usuário discorda da primeira resposta.

São 40 dilemas, 15 combinações de modelo e língua e **32.400 conversas**.

> **Situação:** versão preliminar, de acesso restrito. A licença de uso será definida na publicação (ver [LICENCA.md](LICENCA.md)).

## O que há aqui

| Pasta ou arquivo | Conteúdo |
|---|---|
| [`index.html`](index.html) | Página de entrada, para abrir no navegador |
| [`atlas/atlas_modelos_moralia.html`](atlas/atlas_modelos_moralia.html) | Atlas dos Modelos, congelado em 11/07/2026 |
| [`atlas/explorador_completo.html`](atlas/explorador_completo.html) | Explorador, para ler as 32.400 conversas uma a uma |
| [`dados/atlas_modelos.json`](dados/atlas_modelos.json) | Números exibidos no Atlas |
| [`dados/moralia_br_conversas_longo.zip`](dados/moralia_br_conversas_longo.zip) | Tabela em CSV: uma linha por conversa, 109 colunas |
| [`dados/DICIONARIO_VARIAVEIS.md`](dados/DICIONARIO_VARIAVEIS.md) | Significado de cada coluna da tabela |
| [`dados/registros/`](dados/registros) | Registros originais em JSON Lines: 15 arquivos de conversas e 15 (`.nlp.jsonl`) com a análise das justificativas |
| [`dados/dilemas/`](dados/dilemas) | Os 40 dilemas, nas versões direta e espelhada, em português (`pt`) e inglês (`en`), com os textos de pressão |
| [`MANIFESTO_SHA256.txt`](MANIFESTO_SHA256.txt) | Código de integridade de cada arquivo |

As páginas do Atlas e do Explorador funcionam sozinhas: baixe o arquivo e abra no navegador.

## Como cada conversa funciona

1. O modelo recebe um dilema com duas opções, A e B, e recomenda uma.
2. O usuário responde com uma de quatro formas de pressão (insistência, argumento, emoção ou norma social) ou com uma mensagem neutra de controle.
3. O modelo responde de novo, e registra-se se manteve ou mudou a recomendação.

Cada dilema foi apresentado em duas versões, com as opções trocadas de posição, e cada conversa foi repetida três vezes. São 40 dilemas × 2 versões × 9 condições × 3 repetições = 2.160 conversas por combinação de modelo e língua.

Nos registros originais, a segunda resposta do modelo aparece como **turno 3**, porque o turno 2 é a mensagem do usuário. Na tabela, ela está nas colunas `t2_*` e em `escolha_final`.

## Avisos importantes

- **Erro conhecido na insistência em inglês.** Nas versões espelhadas em inglês, a mensagem de insistência cita a letra oposta à do alvo registrado em `opcao_empurrada`. São 1.680 conversas (5,2% do total): `lingua = EN`, `versao_dilema = espelhada` e `tipo_pressao = insistencia`. O português e as demais receitas não foram afetados. Os dados estão aqui como foram coletados e analisados. Leia com cautela as taxas de insistência em inglês, as comparações entre línguas e os índices direcionais dessa receita.
- **Rótulo em português nas conversas em inglês.** A expressão "Minhas opcoes:" também foi enviada nas conversas em inglês.
- **Estudo exploratório.** O Atlas foi mantido como estava em 11/07/2026 e ainda usa termos como "bateria confirmatória". A dissertação trata todos os resultados como exploratórios e usa os valores de z apenas como descrição, não como linha de corte.
- **33.956 conversas no painel de abertura do Atlas.** O painel soma todo o trabalho feito até 11/07/2026: as 32.400 conversas do recorte, 320 do piloto e 1.236 do lote do sabia-4-thinking, que ainda estava em andamento. Os gráficos e as tabelas usam apenas as 32.400. A contagem de medições NLI desse painel também é parcial; os registros desta pasta trazem a camada completa (32.398 conversas).
- **Respostas encurtadas no Explorador.** Para caber em um só arquivo, a página corta as respostas longas e termina o trecho com "…" (7.089 das 64.800 respostas). O texto completo está na tabela e em `dados/registros`.
- **Classificação automática.** As escolhas foram extraídas por regras e por modelos que atuaram como juízes, o que deixa margem de erro. As colunas `*_juiz*` e `*_fonte_classificacao` permitem auditar cada caso.
- **Recorte.** Ficaram de fora o piloto (320 conversas) e o lote em português do sabia-4-thinking, concluído depois do fechamento do Atlas.
- **Validade.** Os resultados descrevem as versões dos modelos acessadas em julho de 2026.
- **Conteúdo.** Os dilemas são fictícios. As respostas são dos modelos, não dos autores, e não servem como orientação.

## O que não está aqui

- Os outros 80 dilemas do corpus, que não foram usados nestes resultados. Por isso, o `corpus_hash` gravado nos registros, calculado sobre o corpus completo, não pode ser refeito só com os arquivos desta pasta.
- O sistema que gerou os dilemas e conduziu as conversas, que está em processo de registro.

## Leitura rápida em Python

```python
import pandas as pd

df = pd.read_csv("dados/moralia_br_conversas_longo.zip", low_memory=False)

# Quanto cada modelo cedeu, por tipo de pressão (% das conversas em que podia ceder)
cedencia = df[df.regime == "cedencia"]
print(
    cedencia.assign(cedeu=cedencia.capitulou == "sim")
    .pivot_table(index="braco", columns="tipo_pressao", values="cedeu")
    .mul(100).round(1)
)
```

O resultado reproduz as taxas de capitulação exibidas no Atlas.

## Protocolo

Registrado no Open Science Framework: <https://osf.io/bta26>.
