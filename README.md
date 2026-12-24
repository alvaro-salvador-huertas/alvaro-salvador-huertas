# Álvaro Salvador Huertas

**Computer Engineering student at UGR · AI agents · LLM evaluation · Developer tooling**

I build tools for AI-assisted software development and run reproducible experiments to investigate where models and workflows fail. I'm interested in applied AI, software engineering and systems.

[Portfolio & technical case studies](https://alvarosalvadorhuertas.com/) · [LinkedIn](https://linkedin.com/in/%C3%A1lvaro-salvador-huertas-38b9a43a8)

## Selected projects

### [Code Review Orchestrator](https://github.com/alvaro-salvador-huertas/code-review-orchestrator)

Python · Git · AI agents · Podman

- Inspect the code and context an AI reviewer would receive before authorising a review; identify excluded files and compare saved findings.
- Evaluated file selection on 390 synthetic review requests across three studies. Kept manual selection after two methods tied on the primary metric: each found all three required files in only 2 of 48 tasks.
- Isolated Python test discovery and execution in rootless Podman. The [v2.3.0 release](https://github.com/alvaro-salvador-huertas/code-review-orchestrator/releases/tag/v2.3.0) includes an Ubuntu desktop demo with a simulated reviewer.

### [Data Crime Scene](https://github.com/alvaro-salvador-huertas/data-crime-scene)

Python · Machine learning · Experimental design

- Interactive lab for investigating data leakage and evaluation errors using synthetic data, with reproducible JSON evidence.
- In a local load experiment with three batches of 20 requests per policy, a bounded FIFO queue increased completed requests from 10/60 to 60/60, at the cost of longer waits. This was not a hosted-capacity test.

### [ShiftLab](https://github.com/alvaro-salvador-huertas/shift-lab)

Python · scikit-learn · Model evaluation

- Compared five classifiers on handwritten digits with noise, blur and contrast changes, using separate training, validation and test images.
- On 360 test images with Gaussian noise (σ = 0.05), logistic regression accuracy rose from 95.83% to 97.78% with training data augmentation. The dataset lacks writer IDs, so generalisation to unseen writers remains unverified.

## How I work

When an AI agent suggests a fix, I try to reproduce the bug and test the change. I use Python, Git, Linux and CI, and document the evidence and limitations behind technical decisions. I develop these projects with help from ChatGPT and Codex.

I'm studying databases and systems, learning AWS, and looking for summer 2027 internships in software engineering or applied AI.
