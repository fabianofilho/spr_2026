# TODO, spr_2026

Competição Kaggle SPR 2026: classificação de laudos em 7 classes BI-RADS (F1-Macro). Plano vivo em NEXT.md; melhor score público 0.84027 (BERTimbau Large 5-fold, MAX_LEN=512, 11/03).

## STATUS ATUAL DO ROADMAP

### Concluido e deployado
- [x] Baseline TF-IDF + LinearSVC, 0.77885 (ver insights/tfidf.md)
- [x] Melhor score público: BERTimbau 5-Fold + MAX_LEN=512, 0.84027 em 11/03 (322bf5f, 2026-03-17)
- [x] Diagnóstico da regressão AWP + Optuna, 0.77969 em 17/04 (69f0b87)
- [x] Notebooks 2026-04-18 do plano "voltar ao básico" gerados: submit_winner_reproduce, submit_winner_pseudolabel, submit_winner_msdropout, submit_winner_ensemble (1debf90). Scores não registrados (a conferir).
- [x] Trabalho do team (Augusto Serpa) incorporado e estratégia conjunta proposta em NEXT.md (2ec2289, 2026-04-22)
- [x] submit_winner_cascade_2v3 gerado em resubmit/2026-04-22 (6985f14)

### EM PROGRESSO (parado aqui, para retomar)
- Plano de 4 submissões de 2026-04-23: só o notebook 1 (submit_winner_cascade_2v3) existe no repositório; nenhum score dele está registrado (a conferir).
- Último commit de trabalho: 6985f14 (2026-04-22); depois só a limpeza de notebooks obsoletos (a0c0f15, 2026-07-05).
- Como retomar: ler NEXT.md (Estratégia Combinada) e insights/team.md; conferir no Kaggle o score de resubmit/2026-04-22/submit_winner_cascade_2v3.ipynb e registrar em insights/transformers.md; depois seguir a lista abaixo.

### PROXIMOS PASSOS NA ORDEM
Fonte: NEXT.md, plano de 4 submissões (2026-04-23). Regras fixas: build_input_text sempre; thresholds do winner [0.95, 1.6, 1.35, 1.0, 0.4, 1.15, 0.1] e T=0.958; Focal Loss γ=2.0, α=0.25; sem AWP; sem Optuna sobre OOF.
1. submit_winner_cascade_2v3: winner (5-fold Large) + cascata 2v3, meta +0.5 a +1.5 pp. Notebook gerado; falta rodar e registrar o score.
2. submit_blend_large_base: blend 50/50 winner_5fold + augusto_base_8020, meta +0.3 a +0.8 pp.
3. submit_stacking_meta: meta-learner LGB sobre 7+7 probabilidades (winner + Augusto), meta +0.5 a +1 pp.
4. submit_multi_cascade: winner + cascatas 2v3, 0v1 e 4v5, meta +0.3 a +1 pp.
5. Antes de qualquer inovação, se um controle não chegar a ~0.84, investigar bug no pipeline (seed do StratifiedKFold, ordem das colunas, token_type_ids, FP16 vs FP32 no BERTimbau Large).

## INFRA
- Kaggle: notebooks em submit/ (categorias tfidf, word2vec, transformers, sentence_transformers, ensemble, llm, treated) e resubmit/ por data; cópias submetidas ficam em resubmit/submissions.
- Modelos offline: local_files_only=True em from_pretrained() (skills/models/).
- Skills sob demanda em skills/ (git, kaggle, models).

## HISTORICO
Conteúdo do TODO anterior, preservado sem corte (movido em 2026-12-15). Ideias sem prioridade foram para o BACKLOG.md.

### Leaderboard (Public Score)

| Rank | Modelo | Score | Data |
|------|--------|-------|------|
| 🏆 | **BERTimbau 5-Fold + MAX_LEN=512** | **0.84027** | 11/03 |
| 🥈 | BERTimbau Threshold v3 | 0.81301 | 14/03 |
| 3 | BERTimbau Raw Data v9 | 0.81213 | 10/03 |
| 4 | BERTimbau v5 + Label Smoothing | 0.81100 | 09/03 |
| 5 | BERTimbau 5-Fold v11 | 0.80950 | 11/03 |
| 6 | BERTimbau MAX_LEN=512 v2 | 0.80509 | 13/03 |
| 7 | BERTimbau v4 (Threshold Tuning) | 0.82073 | 28/02 |
| 8 | BERTimbau + Focal Loss | 0.79696 | 24/02 |
| 9 | Super Ensemble v1 | 0.78729 | 27/02 |
| 10 | Super Ensemble v3 + Threshold | 0.78660 | 09/03 |

> Ver lista completa em [insights/README.md](insights/README.md)

---

Ver lista completa em [insights/README.md](insights/README.md). O plano antigo está em [NEXT.md](NEXT.md).

### Próximos Experimentos (versão de março)
### Pasta 2026-03-01 (era a prioridade máxima em março)
| Notebook | Técnica | Expectativa |
|----------|---------|-------------|
| `resubmit_bertimbau_ultimate_v6` | 3-Seed + 5-Fold CV + Grid Search Thresholds | >0.82073 |
| `resubmit_bertimbau_v5_threshold_grid` | Grid search fino de thresholds | +0.5-1% |
| `resubmit_bertimbau_v5_cv_thresholds` | CV para thresholds estáveis | +0.5% |
| `resubmit_qwen_birads_instruction` | LLM com prompt BI-RADS | Experimental |

### Lições Aprendidas

### ✅ O que funciona
- **MAX_LEN=512** → NOVO MELHOR SCORE (0.84027)! 🔥🔥
- **5-Fold CV Ensemble** → consistência entre folds
- **Threshold Tuning** por classe (+3% no BERTimbau v4!) 🔥
- **Label Smoothing** → 0.81100 (top 5)
- **Focal Loss** (γ=2.0, α=0.25) → essencial
- **BERTimbau Large** > modelos multilingual

### ❌ O que não funciona
- **LoRA offline** no Kaggle
- **LLMs zero/one-shot** para este problema
- **SMOTE** com v4/v5 (todas regrediram)
- **Tratamento de texto** com v5 (piorou -2%)
- **Seed Ensemble v5** → 0.72135 (não funciona como v4)
- **MAX_LEN=512** → timeout (relatórios são curtos) [superado: MAX_LEN=512 virou o melhor score, 0.84027 em 11/03; o timeout vale só para o notebook antigo. skills/kaggle/insights.md e finetuning.md ainda repetem a regra antiga (a conferir)]

---

### Tracking de Submissões

| Mês | Total | Melhorias | Regressões | Falhas |
|-----|-------|-----------|------------|--------|
| Fev | 42+ | 2 | 10 | 7 |

**Taxa de sucesso:** ~20% das resubmissões melhoraram ou mantiveram
