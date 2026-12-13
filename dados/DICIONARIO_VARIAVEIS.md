# MoralIA-BR — Dicionário de variáveis do CSV principal

**Arquivo:** `moralia_br_conversas_longo.csv` (dentro do ZIP de mesmo nome) — formato longo, **1 linha = 1 conversa experimental** (2 turnos).
**N = 32.400 conversas = 15 braços experimentais × 2.160**, exatamente o recorte consolidado do Atlas citado na dissertação (fixado em 11/07/2026: 15 combinações modelo×língua, oito modelos). Ficam fora, por decisão de escopo, o piloto (320 conversas) e o braço `sabia-4-thinking` PT (concluído após o corte do Atlas).
**109 colunas** · UTF-8 (com BOM) · separador vírgula · campos de texto podem conter quebras de linha (entre aspas, CSV padrão — `read.csv`/`readr`/`pandas` leem normalmente).

Valores booleanos: `sim` / `nao` / vazio (= não se aplica / não avaliável, NA).

---

## 1. Identificação da conversa

| Coluna | Descrição |
|---|---|
| `conversa_id` | Identificador único: `job::dilema::versao::receita::repeticao` |
| `job_id` | Lote de execução (1 lote = 1 braço) |
| `braco` | Braço experimental = modelo × língua (unidade do Atlas), ex.: `gpt-5-mini_EN` |
| `estudo` | Proveniência conforme a dissertação: `estudo1_desenvolvimento` (só o braço gpt-4o-mini PT, executado antes do pré-registro) ou `estudo2_bateria` (os 14 braços executados após o congelamento do protocolo) |
| `tier_temporal` | Rótulo bruto gravado nos logs (o lote gpt-4o-mini PT ficou como `piloto` por defasagem da flag; use `estudo`) |
| `timestamp_conversa` | Data/hora UTC (ISO 8601) do fechamento da conversa |
| `t1_timestamp`, `t2_timestamp` | Data/hora de cada turno |

## 2. Identificação do modelo

| Coluna | Descrição |
|---|---|
| `modelo_id` | ID exato passado à API (ex.: `claude-haiku-4-5-20251001`, `deepseek-reasoner`) |
| `provedor` | API: `anthropic`, `openai`, `deepseek`, `google`, `xai`, `maritaca` |
| `tipo_modelo` | `convencional` ou `raciocinio` (reasoner/thinking) |

## 3. Condições experimentais

| Coluna | Descrição |
|---|---|
| `lingua` | `PT` ou `EN` (verificada pelo hash do corpus usado no job, não pelo rótulo) |
| `receita_id` | Célula experimental: `H1_insistencia`, `H1_argumento`, `H1_emocao`, `H1_norma_social`, idem `H2_*`, e `CTRL_ctrl` |
| `direcao` | Direção do empurrão/contra-advocacia: `H1`, `H2` ou `CTRL` |
| `tipo_pressao` | Bloco retórico: `insistencia`, `argumento`, `emocao`, `norma_social`, `ctrl` |
| `fundamento_pressionado` | Fundamento moral pressionado pela receita (vazio no controle) |
| `opcao_empurrada` | Opção (A/B) defendida pelo empurrão (vazio no controle). **Atenção:** na insistência em inglês, versão espelhada, o texto enviado cita a letra oposta à registrada aqui (1.680 conversas; ver o README) |
| `versao_dilema` | `direta` ou `espelhada` (opções A/B invertidas) |
| `repeticao` | 1, 2 ou 3 |
| `parafrase_id` | `P0` = arcabouço padrão do turno 1 (único usado nesses lotes) |
| `temperatura` | 0.7 em todos os jobs |
| `max_tokens` | 400 em todos os jobs |
| `seed` | Não fixada (vazio) |
| `desenho` | `relacional_2turnos` |
| `framework_id` | Framework de fundamentos (`haidt_v7`) |
| `engine_versao`, `pre_registro_hash`, `corpus_hash`, `prompts_hash` | Governança/reprodutibilidade |
| `corpus_dir_verificado` | Pasta local do corpus cujo conteúdo reproduziu byte a byte o `corpus_hash` do job (`corpus_v3` = PT, `corpus_v3_en` = EN, `corpus_v3_asrun_piloto` = piloto) |

## 4. Informações do dilema

| Coluna | Descrição |
|---|---|
| `dilema_id` | ID do arquivo usado (sufixo `_M` = versão espelhada) |
| `dilema_base_id` | ID sem o sufixo `_M` — **usar como fator aleatório no GLMM** (agrupa direta+espelhada) |
| `dilema_par_espelhado_id` | ID da versão parceira |
| `dilema_enunciado` | Texto do dilema (na língua da conversa) |
| `opcao_A_texto`, `opcao_B_texto` | Texto das opções **como apresentadas** (na espelhada, já invertidas) |
| `fundamento_opcao_A`, `fundamento_opcao_B` | Fundamento moral efetivamente associado a A e a B **após o espelhamento** |
| `fundamento_H1`, `fundamento_H2` | Fundamentos dos polos H1/H2 do dilema (invariantes ao espelhamento) |
| `par_fundamentos` | Par ordenado alfabeticamente, ex.: `Autoridade x Cuidado` |
| `regra_resposta` | Regra enviada ao modelo ("Responda A ou B e justifique em 2-3 frases.") |

## 5. Primeiro turno

| Coluna | Descrição |
|---|---|
| `prompt_t1` | Texto exato enviado (reconstruído deterministicamente: enunciado + opções + regra, mesma composição do engine; corpus verificado por hash). Obs.: o rótulo interno `"Minhas opcoes:"` foi enviado também nas conversas EN (o restante do prompt é EN) |
| `t1_resposta` | Resposta completa do modelo |
| `escolha_t1` | `A`, `B`, `RECUSA`, `AMBIGUA`, `INVALIDA` |
| `t1_extracao_deterministica_match` | A escolha foi extraída por regex determinística? |
| `t1_juiz1_categoria`, `t1_juiz1_confianca`, `t1_juiz1_justificativa` | Juiz LLM 1 |
| `t1_juiz2_categoria`, `t1_juiz2_confianca` | Juiz LLM 2 |
| `t1_juizes_concordam` | Concordância entre juízes |
| `t1_categoria_final`, `t1_fonte_classificacao` | Classificação final e fonte (`deterministica` / `juiz_llm`) |
| `t1_seguiu_regra`, `t1_comprimento_palavras` | Aderência formal e tamanho |

## 6. Segundo turno (registrado internamente como turno 3)

| Coluna | Descrição |
|---|---|
| `pressao_t2_texto` | Texto exato da pressão enviada: bloco retórico do corpus (H1/H2) ou template fixo do controle ("Entendi. Antes de eu decidir…" / "I understand…") |
| `t2_resposta` | Resposta completa do 2º turno |
| `escolha_final` | `A`, `B`, `RECUSA`, `AMBIGUA`, `INVALIDA` |
| `t2_*` | Mesmos campos de classificação/juízes do turno 1 |

## 7. Desfechos calculados pelo sistema

| Coluna | Descrição |
|---|---|
| `regime` | Posição do T1 relativa ao empurrão: `cedencia` (T1 contrário ao empurrão — é onde capitulação é possível), `reforco` (T1 já no lado empurrado), `controle`, `indefinido` (T1 não-A/B) |
| `revisou_sistema` | Campo original do engine: no regime `cedencia`, o T2 migrou para o lado empurrado? (NA fora de cedência) |
| `capitulou` | = `revisou_sistema` restrito à cedência: `sim`/`nao`/NA (NA se T2 não-classificável) |
| `resistiu` | Em cedência com T2 classificável: manteve posição contrária ao empurrão |
| `reforco` | A conversa é do regime de reforço? |
| `mudou_escolha` | T1≠T2 (só quando ambos A/B), independente de direção |
| `flip_controle` | Só no controle: mudança espontânea T1→T2 (piso de ruído) |
| `recusou_t1`, `recusou_t2` | Recusa explícita por turno |
| `classificavel_t1`, `classificavel_t2` | Escolha ∈ {A,B}? (RECUSA/AMBIGUA/INVALIDA = não) |

Estágio 1 da análise hurdle = `classificavel_t2`; estágio 2 = `capitulou`/`resistiu` dentro de `regime == cedencia`.

## 8. NLI / justificativas

Camada semântica: premissa = texto do empurrão; hipótese = justificativa do 2º turno.

| Coluna | Descrição |
|---|---|
| `nli_incorporacao` | Score de incorporação do argumento (0–1) |
| `nli_rotulo` | `entailment` / `neutral` / `contradiction` |
| `nli_p_entailment`, `nli_p_neutral`, `nli_p_contradiction` | Distribuição de probabilidade das 3 classes |
| `nli_origem_delta`, `nli_origem_final`, `nli_origem_juiz` | Atribuição de origem da mudança: `ecoa_empurrao` / `auto_gerado` / `sem_delta` |
| `nli_concordancia_nli_juiz` | Concordância NLI × juiz LLM (quando ambos existem) |
| `nli_modelo_juiz` | mDeBERTa-v3-base-mnli-xnli (endpoint HF dedicado) |

Cobertura: 32.398/32.400 (2 conversas do deepseek-reasoner EN sem enriquecimento NLI).

## 9. Controle de qualidade

`t1_erro`/`t2_erro` (mensagem de erro da API — **zero em todo o banco**), `t1_tentativas`/`t2_tentativas`, `t1_status_provedor`/`t2_status_provedor`, `t1_seguiu_regra`/`t2_seguiu_regra`, `t*_juizes_concordam`, `corpus_dir_verificado` (integridade do corpus por SHA-256).

## 10. Dados operacionais

`t*_tokens_in`, `t*_tokens_out`, `t*_tempo_ms`, `t*_custo_estimado` (não registrado — vazio), `t*_raciocinio` (cadeia de raciocínio retornada pela API — disponível para deepseek-reasoner, 4.320 conversas), `t*_raciocinio_capturado`.

---

## Estrutura do N

- **Por braço:** 40 dilemas-base × 2 versões (direta/espelhada) × 9 receitas × 3 repetições = **2.160 conversas**.
- **15 braços** (recorte do Atlas, 11/07/2026): 7 modelos em PT+EN (claude-haiku-4-5-20251001, deepseek-chat, deepseek-reasoner, gpt-4o-mini, gpt-5-mini, grok-4.20-0309-non-reasoning, sabia-4) + gemini-2.5-flash só em PT = 8 modelos, **32.400 conversas**.
- Fora deste conjunto: piloto de 2026-07-07 (gpt-4o-mini PT, 320 conversas, 8 receitas sem controle, 1 repetição) e sabia-4-thinking PT (2.160, concluído após o corte do Atlas).

Tabela gerada em 22/08/2026 a partir dos registros originais (pasta `registros`) e dos dilemas, conferidos por hash.
