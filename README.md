# Wireless Security Investigation

Prepared for submission by Andrew Skoblov.

A worked Jupyter lab using synthetic campus records to investigate four wireless incidents and compare security controls across eight scenarios under a 75-point budget.

- [Lab notebook](WirelessSecurityInvestigationLab.ipynb) contains evidence, completed responses, and simulation results.
- [Class report](SUBMISSION.md) ([Word version](Wireless-Security-Investigation-Report.docx)) summarizes the evidence, recommendations, and limits.

The revised 67-point bundle prevents seven modeled outcomes and reduces one. Protected Management Frames reduce the remaining forged-deauthentication scenario for capable clients. The original Science Hall incident still has insufficient evidence for attributing the outage.

## Reproduce

Open the notebook in Google Colab. Run the setup cells and then run the lab in order. The setup uses Ollama and defaults to Llama 3.2 3B. A GPU runtime speeds up model inference. The simulator does not require a model. To run the deterministic control comparison alone, run the lab helper, control-menu, rules, initial-selection, and revised-selection cells in order.

The original notebook template and datasets were provided with the assignment. The worked analysis was drafted with AI assistance. The data and scenarios are fictional.

The saved outputs were generated with Llama 3.2 3B Instruct locally via llama.cpp using the same prompts and schemas. A new Ollama run can produce a different model recommendation.
