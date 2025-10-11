# Kidney-Disease-Classification



# How to run?
### STEPS:

Clone the repository

```bash
https://github.com/gautham-g-n/Kidney-Disease-Classification
```

### STEP 01 - Install Anaconda & Initialize Conda for PowerShell
Open Anaconda Prompt and run: 
```bash
conda init powershell
```


### STEP 02 - Create a Conda environment after opening the repository in PowerShell

```bash
conda create --name mlenv python=3.10
```

```bash
conda activate mlenv
```


### STEP 03 - install the requirements
```bash
pip install -r requirements.txt
```

```bash
# Finally run the following command
python app.py
```

Now,
```bash
open up you local host and port
```

## Workflows

1. Update config.yaml
2. Update secrets.yaml [Optional]
3. Update params.yaml
4. Update the entity
5. Update the configuration manager in src config
6. Update the components
7. Update the pipeline 
8. Update the main.py
9. Update the dvc.yaml
10. app.py