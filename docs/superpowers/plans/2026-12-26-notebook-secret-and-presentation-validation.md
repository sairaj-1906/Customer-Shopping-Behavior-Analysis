# Notebook Credential and Presentation Validation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remove the notebook’s embedded database password and verify the README and project presentation match the requested caveats and repository contents.

**Architecture:** Keep the notebook’s existing SQLAlchemy/SQL workflow, replacing only the database connection configuration with environment variables and a SQLAlchemy URL object. Make only documentation corrections that verification shows are needed.

**Tech Stack:** Jupyter Notebook, Python, SQLAlchemy, PyMySQL, Markdown

**Spec:** User request in conversation

## Global Constraints

- Do not commit database credentials or environment files.
- Preserve the existing database/table workflow.
- Retain the README corrections for subscription data quality, Summer, Express shipping, loyalty segments, subscriber spend, limitations, screenshots, requirements, and report/PPT project structure.
- Password removal in a new commit does not remove secrets from Git history; state this for the repository owner.

## Review Focus

- Missing `MYSQL_PASSWORD` should fail with a clear configuration error, not silently use a default.
- Passwords containing URL-special characters must work via SQLAlchemy `URL.create`.
- README claims should match CSV/dashboard/report/project files.
- Repository structure should list actual report/PPT filenames.

---

### Task 1: Replace notebook password configuration

**Files:**
- Modify: `CustomerShoppingBehaviorAnalysis.ipynb`
- Test: Notebook JSON and source inspection

- [ ] **Step 1:** Replace the database connection source cell with environment-variable reads for `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_HOST`, `MYSQL_PORT`, and `MYSQL_DATABASE`, with `MYSQL_USER` default `root`, `MYSQL_HOST` default `localhost`, `MYSQL_PORT` default `3306`, and `MYSQL_DATABASE` default `customer_behaviour`.
- [ ] **Step 2:** Require `MYSQL_PASSWORD`; if unset or blank, raise `ValueError("MYSQL_PASSWORD environment variable is required")`.
- [ ] **Step 3:** Build the SQLAlchemy connection using `URL.create("mysql+pymysql", username=username, password=password, host=host, port=int(port), database=database)` so special characters are handled safely.
- [ ] **Step 4:** Inspect the notebook JSON for the former embedded password and verify no string matching `password = "root"` remains.
- [ ] **Step 5:** Parse the notebook JSON and verify the connection source contains environment-variable usage and `URL.create`.

### Task 2: Verify README and project presentation metadata

**Files:**
- Modify: `README.md` only if verification finds a mismatch
- Test: README/source and filesystem inspection

- [ ] **Step 1:** Verify the README dashboard screenshot is linked and `dashboard-preview.png` exists.
- [ ] **Step 2:** Verify `requirements.txt` exists and `pip install -r requirements.txt` is documented.
- [ ] **Step 3:** Verify report/PPT filenames in Project Structure match files in the repository root.
- [ ] **Step 4:** Verify Limitations covers the absolute subscription pattern and absence of an online/offline channel column.
- [ ] **Step 5:** Verify key README cautions remain: Express significance untested, Summer is weak/experimental, subscriber spend is not higher, and loyalty segmentation is spread-based.

### Task 3: Final repository verification

**Files:** Repository files changed by Tasks 1–2

- [ ] **Step 1:** Run JSON parsing and targeted secret-pattern checks.
- [ ] **Step 2:** Inspect `git diff --check` and the final diff.
- [ ] **Step 3:** Report that Git history may still contain the password and recommend credential rotation/history remediation.
