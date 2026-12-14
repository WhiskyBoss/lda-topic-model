# LDA 主題模型 · LDA Topic Model

Latent Dirichlet Allocation with **collapsed Gibbs sampling**, implemented from scratch in a single self-contained `index.html` (zero external dependencies).

## Features
- Collapsed Gibbs inference: θ and φ are integrated out; each token's topic assignment is resampled from
  `p(z=k|z₋ᵢ,w) ∝ (n_dk+α)(n_kw+β)/(n_k+Vβ)` with exact decrement/increment bookkeeping of the three count tables.
- Built-in demo corpus （示意範例）: 24 short documents with 4 planted themes （運動／科技／美食／財經）, plus a textarea to paste your own whitespace-tokenised corpus.
- Controls: number of topics K (2–8), Dirichlet priors α and β, sweeps per run, random seed; animated runs and single-sweep stepping.
- Live views: per-topic top words φ with probability bars, per-document topic mixtures θ as stacked bars, training perplexity curve (point-estimate approximation, labelled as teaching approximation on-page).
- Seeded RNG (mulberry32) for reproducible runs; core logic exposed as `window.__app` for testing.

## Disclaimer
非營利教育用途之教學模型。語料為示意範例，推論結果僅供學習 LDA 與 Gibbs 採樣原理，不構成任何研究、商業或決策建議。For non-profit educational use only; all data is illustrative demo data.
