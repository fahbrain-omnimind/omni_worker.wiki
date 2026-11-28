# Lab Studies & Development Roadmap

## Recent Empirical Studies (`omni_worker` + Gemma 4)
- **Computação Psicanalítica v3.1 (Dodecatíade × Kernel Soberano):** [Doxihewu-OmniMind-Kernel](https://github.com/fahbrain-omnimind/Doxihewu-OmniMind-Kernel) · [Portal](https://fahbrain-omnimind.github.io/Doxihewu-OmniMind-Kernel/)
- **[`OW-STU-019`](https://github.com/fahbrain-omnimind/omni_worker/blob/master/docs/studies/OW-STU-019_llm_kernel_triadic_coupling_4reps.md):** Acoplamento LLM–Kernel Triádico (`144` runs / `4` repetições calibradas `B0/B1/B2`, testes-t pareados `p < 1e-9` em `R_pair`/`R_triad` e geometria `.npz`).
- **[`OW-STU-020`](https://github.com/fahbrain-omnimind/omni_worker/blob/master/docs/studies/OW-STU-020_pyphi_iit3_gemma_circuit_audit.md):** IIT 3.0 (`PyPhi 1.2.0`) sobre o Markov Blanket (`15` runs `Gemma + IIT3`, `major_complex=['M','R']`, `Cut [R] ━━/ /━━➤ [M]`, cruzamento `omni_node` `122,485` linhas).
- **[`OW-STU-021`](https://github.com/fahbrain-omnimind/omni_worker/blob/master/docs/studies/OW-STU-021_autonomous_dual_brain_2h_study.md):** Sessão autônoma dual-brain `2h` (`39` turnos, `39/39` `.npz`, `degen=0`) e validação multi-atividade de `CMC + Γ + PRC_i` (`21` runs).
- **[`OW-STU-022..024`](https://github.com/fahbrain-omnimind/omni_worker/blob/master/docs/design/OW-STU-024_consolidado_arquitetura_matematica_acervo.md):** Cruzamento Teoria × Código × Acervo (`2.402.192` vetores FAISS, `610.040` nós `acervo_hypergraph`).

## Pending Development & Research Roadmap
1. **`O1`:** Incrementalizar o cálculo de MIP em `kernel_daemon/phi_meta.py` (orçamento `< 25s`).
2. **`E1 + C1`:** Ancorar `Mesh464` (`mesh_464d.py`) com `CMC + Γ + PRC_i` em stress-test de ruído de fase sobre `acervo_hypergraph.sqlite`.
3. **`E3`:** Medir redução de `pred_err` com `imagination → sovereign_logic` fechado em baterias OOD.
