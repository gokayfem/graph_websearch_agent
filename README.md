
# Custom WebSearch Agent with LangGraph

### Watch the Tutorial:
[![Watch this video on YouTube](https://img.youtube.com/vi/R-o_a6dvzQM/0.jpg)](https://www.youtube.com/watch?v=R-o_a6dvzQM)


### Agent Schema:
![Agent Schema](schema_diagram/LanGraph.png)


### Prerequisites

#### Environment Setup
1. **Install Anaconda:**  
   Download Anaconda from [https://www.anaconda.com/](https://www.anaconda.com/).

2. **Create a Virtual Environment:**
   ```bash
   conda create -n agent_env python=3.11 pip
   ```
   
3. **Activate the Virtual Environment:**
   ```bash
   conda activate agent_env
   ```

### Clone and Navigate to the Repository
1. **Clone the Repo:**
   ```bash
   git clone https://github.com/john-adeojo/graph_websearch_agent.git
   ```

2. **Navigate to the Repo:**
   ```bash
   cd /path/to/your-repo/graph_websearch_agent
   ```

3. **Install Requirements:**
   ```bash
   pip install -r requirements.txt
   ```

### Configure API Keys
1. **Open the `config.yaml`:**
   ```bash
   nano config.yaml
   ```

2. **Enter API Keys:**
   - **Serper API Key:** Get it from [https://serper.dev/](https://serper.dev/)
   - **OpenAI API Key:** Get it from [https://openai.com/](https://openai.com/)

### Run Your Query
```bash
python -m app.app
```
Then enter your query.

## Citing this fork

For the original work, please cite [john-adeojo/graph_websearch_agent](https://github.com/john-adeojo/graph_websearch_agent) and follow its citation instructions. Use the entry below to identify this fork.

Fork maintained by [Gökay Aydoğan](https://www.researchgate.net/profile/Goekay-Aydogan-2) at [fal.ai](https://fal.ai) ([ORCID](https://orcid.org/0000-0002-2343-9433) · [gokay@fal.ai](mailto:gokay@fal.ai)).

<details>
<summary>📚 <i>BibTeX</i></summary>

```bibtex
@misc{aydogan2024graphwebsearchagent,
  author       = {{john-adeojo/graph\_websearch\_agent contributors} and Gökay Aydoğan},
  title        = {{graph\_websearch\_agent (gokayfem fork of john-adeojo/graph\_websearch\_agent)}},
  year         = {2024},
  howpublished = {\url{https://github.com/gokayfem/graph_websearch_agent}},
  note         = {GitHub fork of john-adeojo/graph\_websearch\_agent, maintained by gokayfem},
  url          = {https://github.com/gokayfem/graph_websearch_agent}
}
```

</details>
