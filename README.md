# Quasi-Identifier Detection in Software Logs

Anonymous replication package for an ICPC Emerging Results and Vision Track submission. The study evaluates large language models on attribute-level quasi-identifier (QI) detection across 15 LogHub-2k datasets.

| Experiment | Notebook | Procedure |
| --- | --- | --- |
| RQ1 | `logbot.ipynb` | Run zero-shot and few-shot prompting and compare predictions with the annotated ground truth. |
| RQ2 | `rq2_replication.ipynb` | Fine-tune Qwen2.5-1.5B and Ministral-8B-2512, then evaluate each model on seen and unseen log sources. |

## Setup

Open the notebooks in JupyterLab with the repository root as the working directory. For RQ1, install the client dependencies in your notebook environment.

```bash
python -m pip install jupyterlab python-dotenv langchain-openai langchain-together langchain-mistralai openai
jupyter lab
```

For RQ2, use an NVIDIA GPU environment with CUDA-enabled PyTorch. Run the notebook's dependency installation cell before loading either model. Record the dependency versions and GPU used for each run.
