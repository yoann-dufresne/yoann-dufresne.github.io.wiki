# Profiling python code

Profiling tools:
- cProfile (default python): Generate a profile file.
```bash
python3 -m cProfile -o profile_file.prof <my_program> <args>
```
- [snakeviz](https://jiffyclub.github.io/snakeviz/): Visualization for python profile file.
```bash
snakeviz profile_file.prof
```