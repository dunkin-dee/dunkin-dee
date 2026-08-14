# Dmitry Dube

Software engineer in Harare, Zimbabwe. I build machine learning systems and the full-stack products around them.

- Lead Developer, RAR Africa, since May 2026
- ML Engineer and AI Solutions Developer, GoPrime Systems, since June 2023

Writeups of everything below, including the work I cannot open source, are at [dmitrydube.online](https://dmitrydube.online).

## Repositories

| Repo | What it is |
| --- | --- |
| [prism](https://github.com/dunkin-dee/prism) | Context manager for local LLMs. Tree-sitter builds a symbol graph, task-biased PageRank ranks it, and the model chooses what to read in full. Includes a coding agent, 365 unit tests, and a benchmark it loses to a forty-line baseline. |
| [multiresolution-transformer](https://github.com/dunkin-dee/multiresolution-transformer) | Forecasts market movement by reading several timeframes of one series inside a single attention stack. Built on a 200GB+ data pipeline with time-aware splits. |
| [meme-sniper](https://github.com/dunkin-dee/meme-sniper) | Records token launches on pump.fun, 36,000 to 65,000 a day, through a four-tier funnel. Bonding-curve maths verified against live data and pinned in tests. |
| [raw-neural-net](https://github.com/dunkin-dee/raw-neural-net) | Deep learning framework on NumPy with every backward pass written by hand. Four optimizers, four loss functions, trained on Fashion-MNIST. |
| [rugscope](https://github.com/dunkin-dee/rugscope) | NLP model classifying Uniswap tokens as scams from their Solidity source code. |

## Closed-source work

Described at [dmitrydube.online](https://dmitrydube.online), source not public.

- **Vehicle rental marketplace.** NestJS API of 24 modules, React web client of 50 pages, Flutter app of 36 screens, four rental products, one API contract. Payments across Stripe, PayPal, and mobile money.
- **Auction price model.** Dual-head network trained on Gaussian negative log likelihood, served from SageMaker, returning a calibrated range and confidence score per valuation instead of a bare number.
- **Offline-first point of sale.** ERPNext as system of record, a Django and SQLite server per site, an Electron terminal with fingerprint auth through a C++ Node addon. Keeps taking orders through a network outage and reconciles afterwards.
- **Firefun.** Events and places discovery for Harare across a Next.js web app, a React Native app, and Cloud Functions on one Firebase backend. 1,600+ places catalogued.
- **Satellite object detection.** Generates its own YOLO training labels by projecting a GPS survey into image pixel space, with no manual annotation.

## Stack

**Languages** Python, TypeScript, Dart, C++, SQL, Bash

**ML** PyTorch, TensorFlow, Keras, scikit-learn, Hugging Face Transformers, sentence-transformers, Ollama

**Backend** NestJS, FastAPI, Django, Node.js

**Frontend and mobile** React, Next.js, React Native, Flutter, Electron

**Data** PostgreSQL, SQLite, Firestore, ChromaDB, Polars, Pandas

**Infrastructure** AWS, Google Cloud, Docker, Nginx, PM2, GitHub Actions, Ubuntu

## Contact

- dima.dube@outlook.com
- [dmitrydube.online](https://dmitrydube.online)
- [linkedin.com/in/dmitry-dube](https://www.linkedin.com/in/dmitry-dube/)
