# Shreya Sebastian

ML and data engineer based in the Netherlands. MSc Computer Science (Artificial Intelligence Technology), TU Delft.

## Highlighted projects

**[Tech Jobs Radar](https://github.com/Shreya-Sebastian/JobRadar)** (live at **[techjobsradar.nl](https://techjobsradar.nl)**)
A job board for the Dutch tech market. It reads employer career sites and pulls fields out of each posting: the skills, the seniority, the language a role asks for. Every change to the extraction rules has to pass a fixed evaluation set in CI before it ships. Built with FastAPI, Postgres and Redis workers. It first ran on Kubernetes on AWS, then moved to a server I host myself.

**[Process mining my own job search](https://github.com/Shreya-Sebastian/job-search-analytics)**
Eight months of my own job search as an event log: dbt and DuckDB build the tables under 16 tests, then PM4Py discovers how an application actually moves. A quality gate recomputes every number in the write-up, so the prose cannot drift from the data. The tested headline: the roles that fitted best replied the least (48% against 91%, p = 0.02).

**[Domain-structured propensity](https://github.com/Shreya-Sebastian/domain-structured-propensity)**
A pre-registered study on public bank data: what does it cost to make a gradient-boosted model follow a reasoning structure written in advance? Constraining each tree to a single factor cost no measurable accuracy, while making every reason depend only on its own facts. Hypotheses were committed before the test months were scored once.

**[Moneytrail](https://github.com/Shreya-Sebastian/Moneytrail)**
Moneytrail reads the CSV exports of four Dutch banks and works out who each payment went to. Bank statements name the same shop in many different ways, so most of the work sits in the matching. Shops that trade under a holding company cannot be matched by any rule, so those cases go to an agent running on a local model. The agent calls five tools, then returns a name, a category and the evidence behind them. Missing evidence produces "unknown" rather than a guess, and any name that no tool returned is rejected. A held-out synthetic world compares three methods: the rules, the same model without tools, and the agent.

**[RetroSTC-Net](https://github.com/Shreya-Sebastian/RetroSTC-Net)**
In the brain, an event after learning can decide whether that learning lasts. RetroSTC-Net applies the same idea to neural networks, where a later event consolidates recent weight changes. A log records which event kept which learning, and deletion experiments test how well that log holds up. On Split-MNIST the method reaches the level of EWC, without beating Synaptic Intelligence. PyTorch, MIT licence.

## Research

**[MSc thesis](https://github.com/Shreya-Sebastian/Activity_Contexts_Clustering)**
The pipeline fuses indoor positioning data with audio recorded in an inclusive preschool. Clustering recovers the activities that make up a school day. Mixed-effects models then compare children with hearing loss against their typically hearing peers, inside each activity.

**[BSc thesis](https://github.com/Shreya-Sebastian/3D_ConvNN_Pollen_Classification)**
The model classifies pollen from whole microscope image stacks with 3D CNNs in PyTorch, rather than from a flat projection. On about 600 stacks a ResNet3D reached 96.7% test accuracy. Pretraining on video raised that to 98.3%. The test set held about 60 stacks, so both numbers are indicative.

**Earlier work:** a [reproduction of an underwater image enhancement paper](https://github.com/Shreya-Sebastian/Deep_Learning_Reproduction_Project) and a [fault-tolerant sensor data ingestion pipeline](https://github.com/Shreya-Sebastian/Software_Architecture_PoC) on RabbitMQ.

## Built for daily use

A home server, shared with my partner, runs more than ten small web apps that we use every day. Each app came out of an everyday problem: cooking from whatever is in the fridge, keeping up with what we want to read or watch, tracking a job search.

The architecture follows one rule. The model only reads and classifies text. Every number, score or ranking is computed in code that can be tested. Each app asks the model for one narrow thing at a time, with the answer constrained to a fixed schema, so a mistake stays in one place.

Measurement has taught more than building. The job agent crawls job sources, then scores each posting against a written set of requirements. A check against 53 entry-level data jobs that were open at the time found 32 of them, missing 21. Half of the misses had a single cause: the agent asked the job board for postings by posting date over the last three days, so a job the board discovered later never arrived. The fix was to ask instead for what the board had newly seen, then to add the sources the check had exposed.

The models run locally on an Ollama server. Where a local model is not good enough, an app can call a hosted one within a monthly budget. The apps run in containers behind one reverse proxy with single sign-on. Each app keeps its own data across deploys. A push to main builds the app that changed, deploys it, then runs a health check.

The server is private, so the [write-up](https://shreyasebastian.com/projects/homelab/) includes the architecture diagram.

## Contact

[Portfolio](https://shreyasebastian.com) · [shreyaseb@gmail.com](mailto:shreyaseb@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shreya-sebastian)
