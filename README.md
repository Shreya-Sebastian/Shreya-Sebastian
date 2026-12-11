# Shreya Sebastian

ML and data engineer based in the Netherlands. MSc Computer Science (Artificial Intelligence Technology), TU Delft.

## Highlighted projects

**[Tech Jobs Radar](https://github.com/Shreya-Sebastian/JobRadar)** (live at **[techjobsradar.nl](https://techjobsradar.nl)**)
A job board for the Dutch tech market. It reads employer career sites and pulls fields out of each posting: the skills, the seniority, the language a role asks for. Every change to the extraction rules has to pass a fixed evaluation set in CI before it ships. Built with FastAPI, Postgres, Redis workers, Kubernetes on AWS, Terraform.

**[Moneytrail](https://github.com/Shreya-Sebastian/Moneytrail)**
Moneytrail reads the CSV exports of four Dutch banks and works out who each payment went to. Bank statements name the same shop in many different ways, so most of the work is in the matching. Some shops trade under a holding company, and no rule can match those. For those I built an agent that runs on a local model. It calls five tools, then gives a name, a category and the evidence it used. It says unknown when the evidence is missing. It also rejects any name that no tool returned. I compared three methods on a held-out synthetic world: the rules, the same model without tools, and the agent.

**[RetroSTC-Net](https://github.com/Shreya-Sebastian/RetroSTC-Net)**
In the brain, an event after learning can decide whether that learning lasts. I built a version of that idea for neural networks: a later event consolidates recent weight changes. A log records which event kept which learning, and deletion experiments test how well the log holds up. I compared the method with EWC and Synaptic Intelligence on Split-MNIST. It reaches the level of EWC, and it does not beat Synaptic Intelligence. PyTorch, MIT licence.

## Research

**[MSc thesis](https://github.com/Shreya-Sebastian/Activity_Contexts_Clustering)**
I fused indoor positioning data with audio recorded in an inclusive preschool. Clustering found the activities that make up a school day. Mixed-effects models then compared the two groups of children inside each activity: those with hearing loss and their typically hearing peers.

**[BSc thesis](https://github.com/Shreya-Sebastian/3D_ConvNN_Pollen_Classification)**
I classified pollen from whole microscope image stacks with 3D CNNs in PyTorch, instead of from a flat projection. On about 600 stacks a ResNet3D reached 96.7% test accuracy. Pretraining on video raised that to 98.3%. The test set held about 60 stacks, so I read both numbers as indicative.

**Earlier work:** a [reproduction of an underwater image enhancement paper](https://github.com/Shreya-Sebastian/Deep_Learning_Reproduction_Project) and a [fault-tolerant sensor data ingestion pipeline](https://github.com/Shreya-Sebastian/Software_Architecture_PoC) on RabbitMQ.

## Built for daily use

My partner and I run a home server with more than ten small web apps on it. We use them every day. Each app came out of a problem I had: cooking from whatever was in the fridge, keeping up with what we want to read or watch, tracking my job search.

The architecture follows one rule. The model only reads and classifies text. Every number, score or ranking is computed in code I can test. Each app asks the model for one narrow thing at a time, and the answer has to fit a fixed schema. A mistake then shows up in one place.

Measuring the apps taught me more than building them. My job agent crawls job sources, then scores each posting against my requirements. It looked right until I checked it against 53 entry-level data jobs that were open at the time. It had found 32 of them and missed 21. Half of the misses had a single cause: the agent asked my job board for postings by posting date over the last three days, so a job the board discovered later never arrived. I changed it to ask for what the board had newly seen, then added the sources the check had exposed.

The models run locally on an Ollama server. If a local model is not good enough, the app can call a hosted one, and each app has a monthly budget for that. The apps run in containers behind one reverse proxy with single sign-on. Every app keeps its own data when it is redeployed. A push to main builds the app that changed, deploys it, then runs a health check.

The server is private, so the [write-up](https://shreya-sebastian.github.io/projects/homelab/) includes the architecture diagram.

## Contact

[Portfolio](https://shreya-sebastian.github.io) · [shreyaseb@gmail.com](mailto:shreyaseb@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shreya-sebastian)
