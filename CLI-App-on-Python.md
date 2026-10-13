When integrating LLM into a real business, there's a pain point: unpredictable token costs. Using AI assistant I developed from scratch a tool addressing that issue at the design stage and packaged it into a Python console application without external dependencies.

The project demonstrates how an engineering approach helps control the economics of AI solutions. **CLI application logic**:
* Tool for scheduled token calculation. I implemented a concept in which the architect designs the pipeline first: describing the steps of AI agents interaction in a JSON file and setting a planned token limit for each step. The console application reads this configuration file and deploys the logic strictly based on the plan. This is a ready-made FinOps solution for estimating architecture costs before running expensive tests.
* Modularity and automatic artifact generation. The application is built on the principle of loose coupling. All logic is isolated into separate modules that are imported into main.py.
* Interactive CLI menu. The tool is designed to be easy to use for architects and managers. I created an intuitive four-item menu that covers the entire workflow:
    - Create a token report from the plan and display it on the screen.
    - Generate an AI agents interaction diagram.
    - Open the diagram in the local software directly from the console.
    - Exit the application.

What this project added to **my skills**:
* Business-minded. I understand the economics of LLM solutions and can create cost-control tools.
* Writing clear code using AI assistant. No heavy frameworks: the project runs on the standard Python library, making it easily portable and scalable thanks to its modular structure.
* Caring about the user. I design clear interfaces and automate routine tasks.
