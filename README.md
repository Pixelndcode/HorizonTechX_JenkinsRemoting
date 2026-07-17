readme = """
# Jenkins Remoting Project

This project demonstrates Jenkins pipeline execution and build automation.

## Features
- Jenkins Pipeline
- Build Automation
- Continuous Integration
- Python Script Execution

## Output
Hello from Jenkins Build Job
"""

with open("README.md", "w") as f:
    f.write(readme)

print("README created")
