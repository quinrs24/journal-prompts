# Journal Prompts — Random past answers & date dropdowns

Upload all six files in this ZIP to the root of your existing GitHub Pages repository, replacing the matching files. Wait for deployment, then close and reopen or refresh the app. Do not clear browser storage: it may contain unsaved drafts.

- Choose **Save session to Google Doc** after writing. If any question has earlier written answers, the app offers optional review.
- **Yes, view past answers** randomly selects one written answer per distinct question, with its original date. Empty responses are excluded. The selection stays fixed while reviewing; a later review may pick a different answer or the same one by chance.
- **No, save now** saves immediately. **Back to writing** cancels without discarding drafts. No matching answers means saving proceeds directly.
- **On This Day** now shows one month, six months and one year ago, each with its date and entry count. Nonempty periods have independent dropdowns, collapsed by default on each visit. Empty dates show “No entries” without a dropdown. All entries for a selected date remain available, including Answer now. One week ago is no longer displayed.
- No change to Google configuration, local storage keys, prompt sync, answer-history schema, or Google Doc formatting. No journal data is deleted.

Validation: JavaScript syntax and local browser tests with simulated Google responses. Live Google authorization and physical phone testing are not included.
