# portfolio_selenium
This is sample portfoilio to showcase my selenium with python skills

What is tested?

How it is tested?

How to build and run test?

Requirement:
You should have following installed before proceeding
Python 3 or new
Google Chrome Browser

1) Clone the repo
2) Create virtual envorinment (python -m venv .venv)
2) Activate the virtual environment (source .venv/Scripts/activate)
3) Install the requirements.txt file (pip install -r requirements.txt)
4) Launch the test pytest /tests/test_add_remove_element.py
5) See the test_result.html for e.g. pytest tests/test_add_remove_element.py

Project Tree
portfolio_selenium/
├── .venv/                              # Virtual environment (excluded from Git)
├── pages/                              # Page Object classes (locators & page actions)
│   ├── __init__.py
│   ├── base_page.py                    # Shared methods (click, fill, wait, screenshot)
│   ├── login_page.py                   # Login page locators & methods
│   └── dynamic_loading_page.py         # Dashboard page locators & methods
├── tests/                              # Pytest test files (assertions & test flows)
│   ├── __init__.py
│   ├── test_login.py
│   └── test_dashboard.py
├── reports/                            # Generated HTML reports & failure screenshots
│   ├── report.html
│   └── screenshots/
├── assets/                             # Optional custom styling for pytest-html
│   └── custom.css
├── conftest.py                         # Pytest fixtures & pytest-html customization hooks
├── pytest.ini                          # Pytest CLI flags (or use pyproject.toml)
├── requirements.txt                    # Project dependencies (pytest, pytest-html, etc.)
└── .gitignore                          # Ignores .venv/, __pycache__/, and reports/

