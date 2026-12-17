# Intuiting-Machine
An intuiting machine.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What is your intuition, machine?" \
  | uvx intuiting-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install intuiting-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
intuiting-machine -a multilogue.txt
```
Or:
```bash
intuiting-machine multilogue.txt > response.txt
```
Or:
```bash
intuiting-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import intuiting_machine
```
