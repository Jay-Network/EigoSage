# EigoSage (jworks:46)

EigoSage is an Android app (Kotlin, Jetpack Compose) for English learners. You point the camera at
English text; on-device ML Kit OCR reads it, Gemini corrects the OCR text, and each word gets IPA and a
CEFR level (A1 to C2). Words at or above the learner's level show in a Difficult Words panel. From there
the learner can study them (built-in SM-2 flashcards), chat with a Gemini tutor persona about the text,
send the words to the sibling app EigoJourney, or talk to a Gemini Live voice tutor. Scans earn J Coins
(the shared JWorks reward currency).

What this lane does day to day:
- Fix bugs and ship small features in the Android app, with unit tests (JUnit + Robolectric, ~177 tests).
- Keep the six project docs current: VERSION, CHANGELOG.md, BUGS.md, MISTAKES.md, IDEAS.md, TODO.md.
- Verify integrations against live services: the J Coin edge functions (earn, balance, spend) and the
  eq-word-transfer function that sends words to EigoJourney.

Small pieces a helper could take:
- Summarize a Gradle or JUnit test log: counts, failing test names, first error line.
- Draft a CHANGELOG entry or a BUGS.md entry from a diff and a short description.
- Check a list of English words: give a likely CEFR level and flag words that look like OCR misreads.
- Label a logcat excerpt: OCR, enrichment, network, or crash, with the key line.

Not for a helper: anything that touches the app's keys, signing secrets or release builds.
