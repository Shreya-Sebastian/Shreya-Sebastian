# Shreya Sebastian

ML and data engineer based in the Netherlands. MSc Computer Science (Artificial Intelligence Technology), TU Delft.

## Highlighted projects

**[Tech Jobs Radar](https://github.com/Shreya-Sebastian/JobRadar)** (live at **[techjobsradar.nl](https://techjobsradar.nl)**)
A live job board for the Dutch tech market. It crawls employer career sites, classifies tech roles and extracts structured fields from each posting, with every change to the extraction rules gated by a golden evaluation set in CI. FastAPI, Postgres, Redis workers, Kubernetes on AWS, Terraform.

**[Moneytrail](https://github.com/Shreya-Sebastian/Moneytrail)**
A local-first tool that reads CSV exports from four Dutch banks, matches noisy statement text to merchants and detects recurring payments, price changes and cancelled subscriptions. For shops no rule can name, a small agent on a local model (qwen3:8b through Ollama) calls five tools, then answers with a name, a category and the tool results it relied on, or answers "unknown". A name that appears in no tool result is rejected. Measured against the rules and against the same model without tools on a held-out synthetic set.

**[RetroSTC-Net](https://github.com/Shreya-Sebastian/RetroSTC-Net)**
Event-gated, retroactive consolidation for neural networks, inspired by synaptic tagging and capture. A consolidation log records which event captured which learning, its faithfulness is tested by deletion, and the method is compared with EWC and Synaptic Intelligence on Split-MNIST. PyTorch, MIT licence.

## Research

**[MSc thesis](https://github.com/Shreya-Sebastian/Activity_Contexts_Clustering)**
Fuses ultra-wideband positioning with LENA audio recorded in an inclusive preschool, recovers activity contexts with unsupervised clustering, and uses mixed-effects models to compare children with and without hearing loss within each context.

**[BSc thesis](https://github.com/Shreya-Sebastian/3D_ConvNN_Pollen_Classification)**
Classifies Urticaceae pollen from whole microscope Z-stacks with 3D CNNs (a custom ConvNet3D and a ResNet3D in PyTorch), comparing whole stacks with subsections. The best model reached 95% test accuracy.

**Earlier work:** a [reproduction of an underwater image enhancement paper](https://github.com/Shreya-Sebastian/Deep_Learning_Reproduction_Project) and a [fault-tolerant sensor data ingestion pipeline](https://github.com/Shreya-Sebastian/Software_Architecture_PoC) on RabbitMQ.

## Built for daily use

A home lab of more than ten small web apps that my partner and I run on our own server and use every day: each app gives a language model one job (understand, classify, extract) while every number and score is computed in code. Push to deploy with health checks, single sign-on, a budget per model. Not public, so here is the [write-up](https://shreya-sebastian.github.io/projects/homelab/).

## Contact

[Portfolio](https://shreya-sebastian.github.io) · [shreyaseb@gmail.com](mailto:shreyaseb@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shreya-sebastian)
