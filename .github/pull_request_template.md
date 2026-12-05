<!--
  Pull Request requirements: https://rs.school/docs/short-track/pull-request-requirements
  Open this PR from `performance_{your-github-account}` into `performance` — never into `main`.
  Mark each item: [x] done · [±] partly done (write the points) · [ ] not done.
  The PR must not contain commented code or leftover/irrelevant files (auto-generated code, node_modules, etc.).
-->

1. Task: https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/performance/performance.md
2. Screenshot:
   <!-- 📸 drag-and-drop a screenshot of the result here -->
3. Deployment: <!-- 🔗 URL -->
4. Done DD.MM.YYYY / deadline DD.MM.YYYY
5. Score: \_\_\_ / 100

- Phase 1: Initial profiling / baseline (\_\_ / 15)
  - [ ] Unoptimized app profiled for sort, search, change year and toggle columns; commit/render durations and flame charts documented with screenshots in `PERFORMANCE.md` (15)
- Phase 2: Apply optimizations (\_\_ / 70)
  - [ ] `useMemo` for computed values (12)
  - [ ] `useCallback` for handlers (12)
  - [ ] `React.memo` to cut unnecessary re-renders (12)
  - [ ] Correct keys for all lists/tables (12)
  - [ ] Virtualization for the large list (22)
- Phase 3: Final profiling / comparison (\_\_ / 15)
  - [ ] Same interactions re-profiled, compared to baseline in `PERFORMANCE.md` with screenshots, % improvement computed per metric (15)

Penalties (check any that apply):

- [ ] No performance report (`PERFORMANCE.md`) (-100)
- [ ] React Compiler / automatic memoization used (-50)
- [ ] No `CHANGELOG.md` (-90)
