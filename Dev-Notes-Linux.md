# Setup
### Create environment for linux
``` bash
mkdir -p ~/venvs
python3 -m venv ~/venvs/bbpl_property_validity
source ~/venvs/bbpl_property_validity/bin/activate
```

### Install fake bpy module (Blender API)
``` bash
pip install --upgrade pip
pip install fake-bpy-module-latest
pip install --upgrade fake-bpy-module-latest
```

### Set VSode Python interpreter
In VSCode, press `Ctrl+Shift+P`, then select `Python: Select Interpreter`, 
and choose the interpreter located at `~/venvs/bbpl_property_validity/bin/python`.

# Best Practices
- Follow the official Blender best practices for addon development:
"Blender best_practice": "https://docs.blender.org/api/current/info_best_practice.html"