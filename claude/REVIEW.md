# WorkedUp review

Dec 21, 2026, from code. Rick's wording, with line breaks and labels added for reading.

- **What it is:** a voice-first card maker for Instagram and Facebook posts, forked from Musings Studio. Gemini (her own key) handles voice edits and AI restyling [found]. The code says it is for Molly [found].
- **Used by:** not confirmed.
- **State:** one commit (Sep 28) and never changed since [found]. It loads without errors [found, tested]. The AI output is checked against allowed values before it is applied [found]. Voice and AI weren't tested, because there is no key. The register listed the wrong repo (NoteGoat); now fixed. It loads any Google Font named by voice, which is outside traffic the README doesn't mention [found].
- **What's left:** a real-use test with a Gemini key, and the red-team PR. Small to medium.
- **Charter:** none directly [inferred].
- **Overlap:** Musings Studio [found].
- **Upkeep:** a Gemini key per phone, and the committed Google client ID and API key in a public repo (whether the key is restricted to the site was not checked).
- **Showcase:** medium; voice to structured edits is an interesting pattern [inferred].
- **Recommendation:** pause.
- **Open question:** who it is for, and whether anyone has tried it.
- **Register decision:** Not reviewed yet.
- **Cross-app note:** all apps run on laustenfaund.github.io and share storage; 8 red-team PRs are still unmerged across the apps, including this one.
