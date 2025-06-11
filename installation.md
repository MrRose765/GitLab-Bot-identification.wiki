# Installation
It is recommended to create a virtual environment to install the dependencies.
```bash
python3 -m venv venv
source venv/bin/activate
```

The dependencies of this project are divided into two parts:
1. **gitbot_utils**: This package contains utility modules to fetch events from GitHub or GitLab,
compute activity mappings, and predict whether a user is a bot or not.
2. Notebooks: Mainly contains analysis and experiments.

You can only install the dependencies `gitbot_utils` if you are not interested in the notebooks.
Be aware that installing only notebook dependencies will not be enough to run some of the notebooks.

## Install gitbot_utils
```bash
pip install src/
```

## Install dependencies for notebooks
```bash
cd src/notebooks
pip install -r requirements.txt
```

*Note*: The `requirements.txt` file contains the dependencies used only in the notebooks. (Mainly for plotting)


## API_KEY management

To manage your API keys securely without modifying the source code, create a `.env` file in the root directory of the project. This file should contain your personal access tokens in the following format:

```env
GITLAB_API_KEY=glpat-<your_gitlab_token>
GITHUB_API_KEY=ghp_<your_github_token>
```