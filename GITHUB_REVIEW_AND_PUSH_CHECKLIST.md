# GitHub Review and Push Checklist

This checklist is for applying the local documentation update pack to the GitHub repository. It deliberately separates source review, file replacement, and the final Git operation.

## 1. Before applying the update

- [ ] Open the current repository and confirm the target branch is `main`.
- [ ] Pull/fetch the latest `main` before comparing or staging files.
- [ ] Confirm none of the six Markdown files changed since the baseline SHAs in `UPDATE_NOTES.md`.
- [ ] Keep a local backup or branch of the current repository state.
- [ ] Do not overwrite the original assessment PDF or certificate.
- [ ] Confirm the target branch is still at the baseline recorded in `UPDATE_NOTES.md`; the recorded values are file blob SHAs, not a commit SHA.

## 2. Review the documentation in this pack

- [ ] Check every recovered prompt against the uploaded text files.
- [ ] Confirm that the two 1.1.0 variants remain separate unless SAP confirms one is the saved wording.
- [ ] Confirm `use role` remains a separator note and is not silently added to the System or User message.
- [ ] Check the exact 2.0.0 User prompt against its screenshot.
- [ ] Check the Gemini, GPT-4.1 nano, and GPT-5-Mini response transcriptions.
- [ ] Check that GPT-5-Mini Feedback ID is `FB-GGX33445-001`.
- [ ] Check the multi-issue User text and preserve the missing final punctuation exactly as visible.
- [ ] Keep the multi-issue screenshot header discrepancy (`2.0.0` vs required `3.0.0`) explicit.
- [ ] Confirm the `SAMPLE_TEST_CASES.md` official sample numbering against the SAP assessment PDF before publication.

## 3. Apply files

- [ ] Replace the six existing Markdown files with the reviewed versions in this pack.
- [ ] Add `UPDATE_NOTES.md` and `GITHUB_REVIEW_AND_PUSH_CHECKLIST.md`; the README links to both.
- [ ] Replace the six existing `03_Screenshots/*.png` files with the sanitized copies in this pack.
- [ ] Add all eight sanitized files in `03_Screenshots/Recovered/`; the README links to them.
- [ ] Add all three files in `03_Screenshots/Reference_Guides/`; the README links to them.
- [ ] Do not add the unrelated October 20 WhatsApp/AWS screenshot.
- [ ] Do not upload a duplicate assessment PDF or certificate.
- [ ] Do not commit `_SOURCE_MATERIAL_NOT_FOR_REPO/`, `ASSET_INVENTORY.txt`, or `PACK_VALIDATION.txt`; these are local audit/support items.
- [ ] Treat `UPDATE_NOTES.md` and `GITHUB_REVIEW_AND_PUSH_CHECKLIST.md` as optional coordination documents, not required project documentation.

## 4. Markdown and repository checks

- [ ] Check every relative Markdown link.
- [ ] Check every screenshot path exists with exactly the same filename and case.
- [ ] Check Mermaid diagrams render on GitHub.
- [ ] Check code fences are balanced.
- [ ] Check JSON snippets are valid JSON only when presented as examples; schema templates with enum descriptions are prompt-shape examples, not literal instance JSON.
- [ ] Search for unsupported phrases such as “implemented API”, “automated routing”, “deployed service”, or “validated JSON” and confirm they are not used as claims.
- [ ] Confirm all missing Assistant-role outputs remain clearly marked missing/unverified.
- [ ] Confirm the six replaced baseline screenshots and eight recovered screenshots contain no browser URL, SAP tenant/environment identifier, workspace ID, or resource-group detail. The supplied unredacted originals must remain outside the public repository.
- [ ] Confirm no access tokens, passwords, customer personal data, or other private data remain in any screenshot.

## 5. Copilot review prompt

Use GitHub Copilot as a secondary reviewer. Do not ask it to invent missing prompts or model outputs. Suggested review instruction:

```text
Review these six Markdown documents for consistency, factual overstatement, broken relative links, inconsistent schema field names, incorrect version mappings, and Markdown errors. Treat PROMPT_DOCUMENTATION.md and the evidence labels as controlling. Do not invent missing original prompts, generated outputs, SAP saves, model parameters, or test results. Keep the 1.1.0 variants separate, retain the 2.0.0/3.0.0 screenshot discrepancy, and do not describe this repository as an executable application. Return findings only; do not modify files or commit changes.
```

## 6. Diff review

- [ ] Inspect `git status --short`.
- [ ] Inspect `git diff --stat`.
- [ ] Inspect `git diff -- README.md PROMPT_DOCUMENTATION.md OUTPUT_SCHEMA.md PROJECT_ARCHITECTURE.md MODEL_COMPARISON.md SAMPLE_TEST_CASES.md`.
- [ ] Inspect untracked screenshots and document additions separately.
- [ ] Confirm no files outside the approved update set are staged.

## 7. Commit and push — only after approval

Suggested commit message:

```text
docs: expand SAP GenAI prompt recovery and evidence records
```

- [ ] Stage only the approved documentation files and screenshots.
- [ ] Recheck the staged diff.
- [ ] Commit after human approval.
- [ ] Push the approved branch.
- [ ] Open the GitHub repository and verify README links, images, and rendered Markdown after the push.

**No commit or push has been made as part of preparing this pack.**
