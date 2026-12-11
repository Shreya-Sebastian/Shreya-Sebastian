# Shreya Sebastian

ML and data engineer based in the Netherlands. MSc Computer Science (Artificial Intelligence Technology), TU Delft.

## Highlighted projects

**[Tech Jobs Radar](https://github.com/Shreya-Sebastian/JobRadar)** (live at **[techjobsradar.nl](https://techjobsradar.nl)**)
A live job board for the Dutch tech market. It crawls employer career sites, classifies tech roles and extracts structured fields from each posting, with every change to the extraction rules gated by a golden evaluation set in CI. FastAPI, Postgres, Redis workers, Kubernetes on AWS, Terraform.

**[Moneytrail](https://github.com/Shreya-Sebastian/Moneytrail)**
Reads the CSV exports of four Dutch banks, works out who each payment went to, then finds which payments repeat. Bank statements name the same shop a dozen different ways, so most of the work is in the matching. Shops that trade under a holding company cannot be named by any rule, so for those I added an agent on a local model. It calls five tools, then answers with a name, a category plus the tool results it used, or it says "unknown". A name that appears in no tool result is thrown away. I compared three approaches on a held-out synthetic world: the rules, the same model without tools, then the agent.

**[RetroSTC-Net](https://github.com/Shreya-Sebastian/RetroSTC-Net)**
Event-gated, retroactive consolidation for neural networks, inspired by synaptic tagging and capture. A consolidation log records which event captured which learning, its faithfulness is tested by deletion, then the method is compared with EWC plus Synaptic Intelligence on Split-MNIST. PyTorch, MIT licence.

## Research

**[MSc thesis](https://github.com/Shreya-Sebastian/Activity_Contexts_Clustering)**
Fuses ultra-wideband positioning with LENA audio recorded in an inclusive preschool, recovers activity contexts with unsupervised clustering, then uses mixed-effects models to compare children with hearing loss against their typically hearing peers within each context.

**[BSc thesis](https://github.com/Shreya-Sebastian/3D_ConvNN_Pollen_Classification)**
Classifies Urticaceae pollen from whole microscope Z-stacks with 3D CNNs (a custom ConvNet3D and a ResNet3D in PyTorch), comparing whole stacks with subsections. The best model reached 95% test accuracy.

**Earlier work:** a [reproduction of an underwater image enhancement paper](https://github.com/Shreya-Sebastian/Deep_Learning_Reproduction_Project) and a [fault-tolerant sensor data ingestion pipeline](https://github.com/Shreya-Sebastian/Software_Architecture_PoC) on RabbitMQ.

## Built for daily use

My partner and I run a home server with more than ten small web apps on it that we use every day. Each app started from a problem I wanted solved, such as cooking from whatever was in the fridge, keeping up with new papers in our fields, or following a job search.

One rule shapes the architecture. The model only reads and classifies language, while every number, score or ranking is computed in code that can be tested. Each app asks the model for one narrow thing at a time, with the answer constrained to a schema, so a mistake shows up in one place rather than spreading through a result.

Measuring the apps taught me more than building them. My job agent, which crawls job sources then scores each posting against my requirements, looked fine until I built a test set: of 53 postings that suited me it had missed 21. I corrected the scoring, and now the labelled set comes before the change.

Models run locally on an Ollama server, with hosted models used only where a local one is not good enough, under a budget per app. The apps are containerised behind one reverse proxy with single sign-on, and per-app volumes keep their data across deploys. A push to main builds, deploys then health-checks the app that changed.

The server is private, so the [write-up](https://shreya-sebastian.github.io/projects/homelab/) carries the architecture diagram.

## Contact

[Portfolio](https://shreya-sebastian.github.io) · [shreyaseb@gmail.com](mailto:shreyaseb@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shreya-sebastian)
