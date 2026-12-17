# Lab Log — devsecops-lab-01

## 2026-12-17 - OverTheWire Bandit Levels 0-1

- **Task:** Connect to OverTheWire Bandit via SSH (port 2220) and retrieve passwords for Levels 0 (`readme`) and 1 (`-`).
- **Expected:** Running `cat -` would print the password file, and SSH would authenticate cleanly.
- **Actual:** `cat -` treated `-` as keyboard input instead of a file, and SSH gave `Permission denied` when pasting `bandit1`'s password into `bandit0`.
- **Root Cause:** Linux CLI tools interpret a lone `-` as standard input (`stdin`), and each Bandit level pairs its own username (`bandit1`) with its password.
- **Fix:** Prefixed the path with `./` (`cat ./-`) so `cat` read the file in the current directory, and matched the exact username (`ssh bandit1@... -p 2220`) without trailing spaces.
- **Proof Test:** Successfully authenticated and landed at the `bandit2@bandit:~$` shell prompt (passwords kept strictly private offline).

---

## Entry Template

- **Date:**
- **Task:**
- **Expected:**
- **Actual:**
- **Root Cause:**
- **Fix:**
- **Proof Test:**
