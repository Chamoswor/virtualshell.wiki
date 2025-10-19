**Single command**
```python
from virtualshell import Shell

with Shell() as sh:
    r = sh.run("Get-Process | Select-Object -First 1 Name")
    assert r.success
```

**Batch**
```python
from virtualshell import Shell

with Shell() as sh:
    rs = sh.run(["Get-Date", "Get-Random", "Get-Location"])  # List[ExecutionResult]
    for r in rs:
        if not r.success:
            print("failed:", r.err)
```