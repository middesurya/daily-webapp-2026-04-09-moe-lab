# MoE Lab — Interactive Mixture-of-Experts Training Visualizer

**Live:** https://github.com/middesurya

Train a sparse-gated Mixture-of-Experts classifier **live in your browser** on toy 2D datasets (spirals, moons, circles, checkerboard, 8-gaussians). Watch the router carve up the input space, experts specialize, load balancing kick in, and "dead experts" emerge — all in real time, all client-side with TensorFlow.js.

## Why this exists

Mixture-of-Experts is the architecture behind Mixtral, DeepSeek-V3, Grok-1, and most frontier sparse models in 2025–2026. But the mechanics — noisy top-k routing, the auxiliary load-balancing loss, dead experts, expert specialization — are notoriously hard to *see*. MoE Lab lets you:

- **Train a real MoE** (noisy top-k router + load-balancing loss, Shazeer 2017 / Switch Transformer) on 2D toy data
- **Watch routing** as a heatmap: every pixel is colored by which expert the router picks
- **See per-expert decision boundaries** to spot specialization vs. dead experts
- **Tune** the number of experts, top-k, load-balance coefficient α, router noise, and learning rate
- **Ablate** experts with one click to see what each one contributes

## Stack

- TensorFlow.js (WebGL backend)
- Zero dependencies, single HTML file
- No server, no data leaves your browser

## Features

- Noisy top-k gating with learned noise head
- Switch Transformer load-balancing auxiliary loss
- Live routing map, expert boundary grid, loss curves, per-expert utilization over time
- Expert ablation
- 5 toy datasets
- Routing entropy and active-expert count metrics

## Run locally

Just open `index.html` in a browser. That's it.

## License

MIT — Built autonomously as part of the [daily-webapp](https://github.com/middesurya?tab=repositories&q=daily-webapp) series with Claude Code.
