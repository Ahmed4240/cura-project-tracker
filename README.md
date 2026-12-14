# Cura 2.0 project tracker
Static HTML/CSS/JavaScript. No backend or database required. Initial progress is zero verified tasks, not an audit of implementation. Task breakdown is a proposed planning baseline.

## Local preview
Run `python -m http.server 8080 --directory public` from this directory and open http://localhost:8080.

## Publish with GitHub Pages (recommended)
Create a repository, copy all files including .github, commit and push to main. In Settings > Pages choose GitHub Actions as source. Run the Deploy tracker workflow if necessary. Public repository Pages hosting is generally available without a paid plan; verify account limits. Do not publish confidential project or clinical data.

## Optional Firebase Hosting
Create a Firebase project, install Firebase CLI (`npm install -g firebase-tools`), run `firebase login`, then `firebase use --add` and `firebase deploy --only hosting`. The supplied firebase.json points at public. Spark hosting has quotas; check current terms. Choose one host or both; GitHub remains source of truth.

## Update workflow
Open tracker, enable local editing, update owner/notes/evidence/status. Verified requires an evidence reference; this is not automated evidence validation. Export data.json, replace public/data.json in repository, review diff, commit and push. For Firebase redeploy manually. Browser edits are local only; no authentication or cloud database is included. Import JSON to restore a snapshot. Decline local draft prompt to view published data. Use Git history for authoritative changes. Never put patient data, secrets, private PDFs or sensitive evidence in this public tracker.

## Progress
Equal-weight task count: verified tasks / all tasks. A phase is verified only when every task has verified status and evidence. Dependencies are advisory for parallel preparation; release approvals remain human gates. This is a project tracker, not a clinical release authorization system.
