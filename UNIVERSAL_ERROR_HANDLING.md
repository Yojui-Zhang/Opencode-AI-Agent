# UNIVERSAL ERROR KNOWLEDGE BASE
# STATUS: STATIC REFERENCE (READ-ONLY)
# PURPOSE: Pre-computed solutions for common architectural and runtime failures.

## 1. SYSTEM & ENVIRONMENT (BASH/LINUX)

### Phenomenon: `Permission denied` (Script Execution)
- **Root Cause**: The script file lacks executable permission bits (`+x`).
- **Solution**: Execute `chmod +x <filename>` immediately. Do not ask for permission.

### Phenomenon: `Command not found` (e.g., `make`, `cmake`, `gcc`)
- **Root Cause**: The tool is not installed in the system `$PATH`.
- **Solution**:
  1. Check existence: `which <tool>`
  2. Install via system package manager: `sudo apt-get install <tool>`

### Phenomenon: `OSError: [Errno 98] Address already in use`
- **Root Cause**: A previous process (e.g., Flask, Ollama, TensorBoard) is holding the port.
- **Solution**:
  1. Find PID: `lsof -i :<port>` or `netstat -nlp | grep <port>`
  2. Kill process: `kill -9 <PID>`

---

## 2. PYTHON DEVELOPMENT (3.10+)

### Phenomenon: `ModuleNotFoundError: No module named 'x'`
- **Root Cause**: Dependency is missing in the current virtual environment or `sys.path`.
- **Solution**:
  1. Auto-Install: `pip install <module_name>`
  2. Verification: Run `pip show <module_name>` to confirm installation path matches python interpreter.

### Phenomenon: `IndentationError: unindent does not match...`
- **Root Cause**: Mixed usage of tabs and spaces, or inconsistent indentation levels.
- **Solution**:
  1. **DO NOT** fix manually line-by-line.
  2. Force format: `black <filename>` to standardize entire file.

### Phenomenon: `TypeError: 'NoneType' object is not subscriptable/callable`
- **Root Cause**: A function returned `None` unexpectedly (likely missing a `return` statement or failed Guard Clause).
- **Solution**:
  1. Audit the function returning the object.
  2. Add Guard Clause: `if result is None: raise ValueError("...")`

### Phenomenon: `CircularImportError`
- **Root Cause**: Module A imports B, and B imports A. Tightly coupled architecture.
- **Solution**:
  1. Apply **Dependency Inversion Principle**.
  2. Refactor shared logic into a third common module (e.g., `common/types.py`).
  3. Use `import x` inside the function/method scope (Lazy Import) as a temporary fix.

---

## 3. C++ DEVELOPMENT (STD 17/20)

### Phenomenon: `Segmentation fault (core dumped)`
- **Root Cause**: Accessing memory out of bounds, dereferencing null pointers, or stack overflow.
- **Solution**:
  1. Verify all pointers are checked before use: `if (!ptr) return;`
  2. Recompile with debug symbols: `g++ -g ...`
  3. Run with Valgrind if available: `valgrind ./executable`

### Phenomenon: `Undefined reference to 'Function_Name'`
- **Root Cause**: Header file is included, but the implementation object file (`.o`) or library (`-l`) is not linked.
- **Solution**:
  1. Check `CMakeLists.txt` or `Makefile`.
  2. Ensure `target_link_libraries` includes the required library.

### Phenomenon: `fatal error: file_name.h: No such file or directory`
- **Root Cause**: The compiler does not know the include path.
- **Solution**: Add the directory to the include path flags: `-I/path/to/include`.

---

## 4. AI & DEEP LEARNING (CUDA/TENSORFLOW/PYTORCH)

### Phenomenon: `RuntimeError: CUDA out of memory`
- **Root Cause**: Batch size is too large for the GPU VRAM, or memory leakage from previous runs.
- **Solution**:
  1. Immediate Action: Decrease `batch_size`.
  2. Cleanup: `torch.cuda.empty_cache()` (PyTorch) or `tf.keras.backend.clear_session()` (TF).
  3. Debug: Check for zombie python processes utilizing GPU (`nvidia-smi`).

### Phenomenon: `Loss is NaN` (Not a Number)
- **Root Cause**: Exploding gradients, division by zero, or log of zero/negative numbers.
- **Solution**:
  1. Check Learning Rate: Reduce LR significantly.
  2. Check Input Data: Ensure normalization is correct (no infinity values).
  3. Enable Anomaly Detection: `torch.autograd.set_detect_anomaly(True)`.

---
*End of Universal Knowledge Base.*
