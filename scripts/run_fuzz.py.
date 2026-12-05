import subprocess
from pathlib import Path

fuzz_script = "fuzzer.py"
PROGRAMS = [
    "program_01", "program_02", "program_03", "program_04",
    "program_05", "program_06", "program_07", "program_08"
]

total = 0
passed = 0
failed = 0
failures = []

for prog in PROGRAMS:
    prog_file = f"programs/{prog}.py"
    seeds_dir = f"campaign_seeds/{prog}"

    if not Path(prog_file).exists() or not Path(seeds_dir).exists():
        print(f"[SKIP] {prog}: missing files")
        continue

    total += 1
    all_ok = True
    for seed in [0, 1, 2]:
        cmd = [
            "python3", fuzz_script,
            prog_file, seeds_dir,
            "--budget", "8000",
            "--seed", str(seed)
        ]
        try:
            r = subprocess.run(cmd, capture_output=True, text=True, timeout=100)
            if r.returncode != 0:
                all_ok = False
                err_line = (r.stderr or r.stdout or "error").strip().splitlines()
                short = err_line[-1][:100] if err_line else "error"
                failures.append(f"[FAIL] {prog} seed={seed}: {short}")
        except subprocess.TimeoutExpired:
            all_ok = False
            failures.append(f"[FAIL] {prog} seed={seed}: timeout")

    if all_ok:
        passed += 1
        print(f"[PASS] {prog}")
    else:
        failed += 1

print()
for f in failures:
    print(f)

print("=" * 30)
print(f"TOTAL: {total}")
print(f"PASSED: {passed}")
print(f"FAILED: {failed}")
print("=" * 30)
