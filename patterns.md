# Patterns

Behaviours I've refined and want reused. Each entry is a spec of what the software does for the user, plus a pinned reference implementation.

**For agents:** implement the behaviours, adapted to the target project's stack and conventions. Read the reference to see how it was done, but don't copy it blindly. Open references at the pinned commit (`git -C <repo> show <commit>:<path>`), not the working tree, because the file may have moved or changed since.

Philosophy behind all of this: `uxphilosophy.md`. Candidates that didn't make the bar: `cut-patterns.md`.

**Entries:** image compression · image paste, drop and pick · chase missing details before asking · save automatically when sure, ask when not · autofill never overwrites the user · do the calendar arithmetic · default to the likely answer · open exactly where the match is · interruptions don't cost work · salvage something when the smart path fails · pull the useful part out of messy input · one input fills many fields · ask at the moment of need, then carry on · resume only what's worth resuming · teach when needed, stop once learned · setup finishes itself · hand off to the inbox and back · small decisions

---

## Image compression (in-browser, before upload)

**Use when:** any web surface where someone picks an image to upload: posters, covers, avatars, gallery images.

**What it does for the user:** they can pick any photo from any device (a 12 MB iPhone HEIC, a screenshot, a PNG export) and it just works. They never see "file too large" for a normal photo and never have to resize anything themselves.

### Behaviours

- Compress client-side before upload. Never ask the user to shrink the file.
- Downscale so the longest edge is at most the max dimension. Never upscale (`scale = min(1, MAX / longestEdge)`).
- Encode as WebP at quality 0.8. If WebP comes back empty or unsupported, fall back to JPEG at 0.8.
- **Keep the original if it's already smaller**, but only when the original is a type the backend accepts directly (jpeg/png/webp). Anything else (HEIC, GIF, BMP…) always goes through conversion, even if the result is bigger.
- Keep the user's filename, swapping in the new extension. Fall back to a sensible name (`image`, `event-poster`) if it's blank.
- Decode with `createImageBitmap` and `close()` it in a `finally` so big photos don't hold memory.
- Reject non-images up front with a plain message ("choose an image"). Check the size cap **after** compression, not before, so big originals still get a chance.

### Settings

| surface | max edge | quality | post-compression cap |
|---|---|---|---|
| Society form images | 1800px | 0.8 | 8 MB |
| backstage event posters | 1440px | 0.8 | 8 MB |
| outout posters | 1600px | 0.82 → 0.72 → 0.62 | 4 MB (target 2 MB) |

Default to 1800 / 0.8 unless the surface has a reason to differ.

### Variant: hard byte budget (outout)

When storage or the backend has a tight limit, step WebP quality down (0.82, 0.72, 0.62) until the result is under the target bytes. Also cap the *source* size (25 MB) so the browser isn't asked to decode something absurd. outout also fills the canvas white before drawing, which is right for posters and photos but wrong for anything that needs transparency (logos, cutouts).

### Caveats

- Animated GIFs flatten to their first frame. Fine for posters. If animation matters, skip compression for `image/gif`.

### References

- **Canonical:** Society, `prepareImage` in `forma/society/components/form-parts.tsx` @ `07ce514`
  (repo: `/Volumes/Abundance/forma/society`)
- backstage: `forma/secure-api/lib/admin/poster-compression.ts` @ `cf53928`. Older version that keeps the original whenever it's smaller, even HEIC. Society's type check fixes that.
- outout: `src/lib/posterCompression.ts` @ `1bb3131` (repo: `/Volumes/Abundance/Projects/outout`). Quality-ladder variant.

---

## Image paste, drop and pick

**Use when:** a form has a main image (poster, cover, hero). The form should accept that image however the user happens to have it.

**What it does for the user:** they screenshot the flyer, the story or the DM and hit ⌘V. Or they drag the image in from another tab, or paste a link to it. There's no "click the upload box first" and no saving to disk.

### Behaviours

**Three ways in, one pipeline.** File picker, drag-and-drop and paste all end up in the same `acceptImage(file | url)` function.

**Paste anywhere on the page, carefully:**
- Listen for `paste` at document level. That way ⌘V works without focusing anything, which is how people actually paste.
- At document level, accept **image data only**: clipboard files, or an `<img>` inside pasted HTML. A URL pasted somewhere random is just text, so don't hijack it.
- Inside the form, also accept image URLs (`text/uri-list`, plain-text links), **unless the paste target is an input, textarea or contenteditable**. Pasting a link into the "website" field must stay a normal paste. An actual image file pasted into a text field is still taken as the image, because nobody pastes binary into a text field on purpose.
- Skip if `event.defaultPrevented` (someone else handled it), if the form is busy, or if an image is already being prepared.
- If a dialog is open and this form isn't inside it, ignore the paste. A paste in a modal must not reach the page behind it.

**Reading what was transferred, in priority order:**
1. an image `File` in `dataTransfer.files`
2. an image item in `dataTransfer.items` (`getAsFile()`)
3. the first `<img src>` in `text/html`. This is what you get when you copy an image from a web page.
4. (if URLs are allowed) the first non-comment line of `text/uri-list`, then `text/plain`.

Only accept `http(s)` URLs with no embedded credentials.

**URL images:** load them in an `Image` with `referrerPolicy = 'no-referrer'` and a 15s timeout before accepting. If one fails: "couldn't load that image. paste the image itself instead". That error tells them what to do next.

**Drag and drop:**
- Highlight the drop zone only when the drag carries something usable (`Files`, `text/html`, `text/uri-list`, `text/plain`), and not while busy.
- Set `dropEffect = 'copy'`.
- On `dragleave`, only un-highlight if `relatedTarget` is outside the zone. Otherwise moving over child elements makes it flicker.

**While it's processing:**
- Show the local image **instantly** via `URL.createObjectURL`, before compression finishes, with an overlay ("making it upload-friendly…").
- After upload, keep showing the local preview until the uploaded image has finished loading (`image.decode()`), then swap. Otherwise the image flashes blank. (Society does this, outout doesn't.)
- If compression fails, remove the preview and show the error inline.
- Reset the file input's `value` afterwards, so re-picking the same file still fires `change`.
- Mobile copy says "tap to select", desktop copy says "select or drop it here". Don't advertise dropping on a phone.

**Optional, if the form can read images:** an image dropped into an *empty* form is a request to read it. Auto-run extraction and only fill blank fields.

### References

- **Canonical:** outout, repo `/Volumes/Abundance/Projects/outout` @ `1bb3131`
  - `src/lib/posterTransfer.ts`: `transferredPoster`, `hasPosterTransfer`, `posterLink`
  - `src/components/EventForm.tsx`: `choosePoster`, `acceptPoster`, the document-level paste `useEffect`, the form `onPaste`, the drop zone
- **Forms with several image slots:** Society, `pastedImages` and `ImageUploadControl` in `components/form-parts.tsx` @ `07ce514` (repo `/Volumes/Abundance/forma/society`). A paste goes to the slot you clicked into. If no slot has focus, it goes to the slot marked as the form's main image. Each slot is tagged `data-image-surface` so slots don't steal each other's pastes. Slots that are `hidden` or `inert` are skipped. Only accepts image files, not URLs.
  - **Hover targets the paste (spec only, not built yet).** With the mouse over an image slot, ⌘V goes to that slot. Order of preference: hovered slot, then focused slot, then the main slot.
    - The hover area is the whole slot: the current image if there is one, the empty picker if there isn't, and the slot's buttons. Put `data-image-surface` on the wrapper around all of them.
    - In a gallery, paste works the same way as drop. Hovering a photo replaces that photo (`[data-photo-index]`). Hovering the add tile or empty space adds to the end.
    - The hovered slot wins even when a text field has focus, because an image file pasted into a text field means nothing. Text pastes are unaffected, since only image files are taken.
    - Check `slot.matches(':hover')` inside the paste handler. There's no hover state to track.
    - Only when `matchMedia('(hover: hover)')` matches. Touch screens leave `:hover` stuck on whatever was last tapped.
    - The main-slot fallback has to yield if any other `[data-image-surface]` in the form is hovered. Otherwise both slots take the paste.
    - Skip a hovered slot that's disabled, busy, `hidden` or `inert`, and fall through to the next in line.

---

## Chase missing details before asking

**Use when:** the software is building a record from something the user pointed at (a link, a page, a screenshot) and the first read comes back incomplete.

**What it does for the user:** they save an event page and get a complete event. They never open the ticket site in another tab to find the start time, or zoom into the poster to read the venue.

### Behaviours

- Read the cheapest source first (structured data on the page). Only go further when something is actually missing.
- Store the partial draft **before** starting slow lookups, so closing the popup or a failed fetch never loses it.
- Escalate by cost. A quick server read of the ticket page is worth it for a missing price or start time. A slow, paid poster scan only runs when the date or venue is still missing.
- Only use a secondary source if it's clearly the same event. Compare the words in the title, ignoring years and site names. The biggest image on a page can be promoting a different show.
- Later sources only fill gaps. They never replace a value the first source had, except to refine the time on the same day.
- Show which stage it's on ("checking tickets", "reading poster") so the wait is legible.
- Stop the moment the user edits the draft. Their edit wins and late results are dropped.
- New facts that matter (date, venue) send the draft to review. Low-stakes facts (price, ticket link) don't.
- Small upgrades are fine: the ticket link becomes the event link, "so friends land where they can buy".
- A poster listing several nights becomes several events, each with its own date and venue.
- Never guess a timezone from the browser for a venue's local time. An ambiguous or nonexistent DST time goes to review instead of a guessed instant.

### References

outout @ `802fca1` (repo `/Volumes/Abundance/Projects/outout`)
- `extension/src/background.ts`: the capture flow (staged enrichment, `showStage`, stopping on manual edit)
- `extension/src/extract.ts`: `sameEvent`, `fillMissing`, `eventDate`

---

## Save automatically when sure, ask when not

**Use when:** an action can usually complete itself but sometimes needs a human decision (saving captured content, importing, filing).

**What it does for the user:** in the common case, one click and it's done. The interface only asks when there's a real decision to make.

### Behaviours

- Auto-save only when there's exactly one result and nothing needs review (venue known, not all-day, timezone confirmed).
- Save to the destination they used last. Remember it on every save.
- Offer **Undo** after an auto-save. Only offer it when something new was created. Undoing a merge into an existing record would destroy their data.
- Several results, or uncertain details, go to explicit review instead.
- Saving something that already exists fills that record's blanks instead of creating a duplicate. Then say exactly what was added ("added the price and venue").
- Once the user has edited the draft, auto-save is off ("this draft was edited. save it when you're ready").
- No destination yet? Create one inline from the destination picker, and the same submit saves the item into it ("create and save").

### References

outout @ `802fca1`
- `extension/src/background.ts`: the `autoSave` branch at the end of capture, and the `save` handler
- `extension/src/popup.tsx`: the saved state (`saved-actions`, `filledLabel`)
- Duplicate matching happens server-side in Nexus.

---

## Autofill never overwrites the user

**Use when:** any machine fill (OCR, extraction, AI, import) writes into a form the user can also type into.

**What it does for the user:** they can start typing and scanning in any order and never lose what they typed.

### Behaviours

- Fill only fields that are still empty. What the person typed always beats what the machine read.
- Fields that depend on each other move as a set. Date, time, end, all-day and timezone are filled together or not at all, so you never get the scanned date with the typed time.
- A blank form plus a dropped image counts as a request to read it, so start the scan automatically. A form with content waits to be asked.
- If the scan finds several candidates, let them pick, labelled by what tells them apart (title · date · venue). Tour dates often share a title.
- Drop results that belong to an input that has since been replaced. Count runs and ignore anything from an old run.
- If recognition fails, say so plainly and leave the form usable ("couldn't spot an event on this poster. add the details below").
- The same rule applies to camera and scroll position. Late-arriving data can move the map to the user's city, but only until they first touch it. After that, nothing takes the camera back (Society, `components/native-map.native.tsx` @ `e343cfd`).

### References

outout @ `802fca1`
- `src/lib/eventScan.ts`: `fillBlanksFromScan`, `eventChoiceLabel`, `isBlankDraft`
- `src/components/EventForm.tsx`: `readPosterDetails`, auto-read in `choosePoster`

---

## Do the calendar arithmetic

**Use when:** any form with start and end dates or times.

**What it does for the user:** they set one thing and everything that depends on it follows. They never recalculate an end time or remember that 1am is the next day.

### Behaviours

- **Moving the start keeps the duration.** The end moves with it.
- **Moving the date moves the end date by the same number of days.**
- **An end time earlier than the start means the next day.** Infer the end date, don't throw an error.
- **Changing timezone keeps the clock time.** 7pm stays 7pm in the new zone, because the event didn't move, the label was wrong.
- **No end time? Assume 2 hours** when something downstream needs one (calendar export).
- **One-tap durations** next to the end time, so they choose "3 hours" instead of computing an end.
- **"Add another date"** starts the next day with the same times and the same overnight offset.
- Toggling all-day off picks sensible times (see the next entry) instead of midnight.

### References

- outout @ `802fca1`: `src/components/EventForm.tsx` (`setDate`, `setTimezone`), `src/lib/eventAllDay.ts`
- backstage @ `0f90b92` (repo `/Volumes/Abundance/forma/secure-api`): `components/admin/EventEditor.tsx` (`setSlotDate`, `addSlot`, start/end `TimeSelect` handlers, `DURATIONS`)
- Nomad @ `e882b80` (repo `/Volumes/Abundance/forma/nomad`): `src/lib/calendar.ts`, `getCalendarDateRange`

---

## Default to the likely answer

**Use when:** any picker, choice or empty field where one answer is much more likely than the others.

**What it does for the user:** the control opens on, or near, what most people pick, so there's less scrolling and adjusting. Even when they change it, they're starting close. Pick the default that minimises total adjustment across everyone.

### Behaviours

**Times and dates**
- **Spec (not built yet):** default the start time by day of the week. Weekends get 19:00, weekdays get 10:00.
- A new manual event starts next Saturday, 19:00–21:00 (outout).
- Time lists start at 06:00, with 00:00–05:45 wrapped to the end, so nobody scrolls through the small hours first (backstage).
- Picking a new date keeps the time already chosen. Turning all-day off gives 19:00–21:00, not midnight.
- Adding a "Time TBD" event to the calendar opens the editor prefilled 19:00–21:00 on its date (Plans).
- A new event's date defaults to 3 days from today, because events are rarely created for the same day (backstage).
- Until the organiser picks an end date, the end is a *suggestion*: as long as this type of event usually runs, and it updates when the type changes. Once they pick one, it's theirs, and moving the start keeps its length (Society).

**Durations: offer answers, not parameters**
- Offer moments people plan in: "3 hours · Tonight · Tomorrow · 3 days". "Tonight" means until 11pm, and it disappears once 11pm is under 3 hours away, so it's never a uselessly short option (Society).

**Answers seed the next question**
- Onboarding: the home country pre-fills "where are you based", but only if they haven't answered it. Going back and changing home never overwrites a different base they chose (Society).
- A new event starts with the organiser's own city and country, and their society if they run just one (Society).
- Adding to the device calendar picks a writable calendar automatically: the default, then the primary, then any writable one (Nomad).

**Selections**
- Opening share mode preselects the next two events, which is the usual share (Plans).
- A wheel of suggested headings opens on the smart pick, placed second so there's an option above and below it. That signals "this scrolls" without losing the default (Plans).
- Only one valid destination? Skip the picker and go straight there (Society invites).
- Lead with the likeliest change. When someone is away, "back home" comes first, with the full location form below it (Society).

### References

- outout @ `802fca1`: `src/lib/drafts.ts` (`manualEventDraft`), `src/components/ui/DateTimePicker.tsx`, `src/lib/eventAllDay.ts`
- backstage @ `0f90b92`: `components/admin/EventEditor.tsx` (`buildTimeOptions`, `defaultDate`)
- Society @ `e343cfd` (repo `/Volumes/Abundance/forma/forma-society-app`): `components/event-form.tsx` (`suggestEnd`, `changeStart`), `components/signal-sheet.tsx` (`presetsFrom`), `app/invites.tsx` (`newCode`), `components/location-sheet.tsx` (`backHome`), `app/onboarding/origin.tsx`, `app/event/new.tsx`
- Plans @ `0c377b1`: `plans/Views/Events/EventListView.swift` (`enterSelectionMode`, the TBD calendar editor), `plans/Views/Events/SharePreviewSheet.swift` (`init`, heading suggestions)
- Nomad @ `e882b80`: `src/lib/calendar.ts` (`getDefaultCalendarId`)

---

## Open exactly where the match is

**Use when:** search results, deep links, schedules: anything where the user arrives looking for one specific spot inside something bigger.

**What it does for the user:** they land on the reason they came. They never re-find the slide, scrub for the moment, or scroll to "now".

### Behaviours

- Open on the matching item inside a group (the right carousel slide, not slide 1).
- Seek video or audio to the matching timestamp.
- Highlight the matched words in captions and transcripts.
- Show *why* each result matched on the result tile itself. Hover adds secondary context, never the primary reason.
- Schedules: a "now" action centres the current item, or the next one if nothing is live. Routine re-renders keep the user's scroll position.
- Day tabs open on today, or the next day that has something on (Nomad, `src/views/Community.tsx` @ `e882b80`).
- **Fast answer now, better answer later.** Show instant local results while the slower smart search runs. Merge the smart results in only if they're for the query still in the box. If the slow search fails, the local results stay (Society `app/(tabs)/map.tsx` @ `e343cfd`, Bloomscroll `app/src/AppRouter.tsx`).

### References

- Bloomscroll @ `489cbfd` (repo `/Volumes/Abundance/Projects/instagram`): `app/src/screens/Detail.tsx` (carousel selection, `initialTimeMs` seek, evidence terms), `app/src/screens/Results.tsx` (evidence on tiles)
- Maiden Voyage @ `f66de28` (repo `/Volumes/Abundance/Projects/mv`): `app.js` `renderSchedule` (`scrollToNow`, scroll preservation)

---

## Interruptions don't cost work

**Use when:** a flow can be cut short by auth, a closed popup or sheet, a paywall or an app switch.

**What it does for the user:** whatever they did before the interruption is still there after it. Logging in, closing the window or upgrading never means doing it again.

### Behaviours

- **Auth:** persist everything entered during onboarding (name, photo, preferences) *before* sending the verification code. After verifying, apply it, update the cached profile and clear the pending payload. They never re-enter setup after login.
- **Transient surfaces (popups, sheets, modals):** closing isn't cancelling. Store the draft somewhere that outlives the UI, keyed to its context (per tab). Reopening restores it.
- Persist each edit as it's made, and make edits win over late background results.
- If background work was cut off mid-way, mark the draft "needs review" rather than dropping it.
- Show an editable draft early (after ~3s) while the slow work continues, so they're not stuck watching a spinner.
- **Paywalls:** remember what was skipped because of a limit. After the upgrade, process it automatically. They never re-select their photos.
- **Quitting:** onboarding answers and the current step persist across app quits and relaunches. They're cleared only once onboarding completes.
- **Failed sends go back where they came from.** A failed chat message returns to the composer with its text and attachment, and the composer gets focus (Nomad). A failed support message keeps its text and image for a one-tap retry (Plans). A multi-image send stops at the first failure and retries only the rest, in order (Bloomscroll).
- **Half a success keeps both halves.** If the list is created but adding its first event fails, open the new list with the event waiting as a draft (outout).
- **Required navigation carries the intent.** "Add event" opens the assistant with the request already sent (Nomad). A backup that has to run on another page navigates there and starts itself, with no second click (Bloomscroll extension).

### References

- Nomad @ `e882b80`: `src/lib/onboarding-carry.ts`, `src/views/Onboarding.tsx` (`handleSubmitEmail`), `src/views/Login.tsx` (`completeOnboardingFromCarry`)
- outout @ `802fca1`: `extension/src/background.ts` (`restore-draft`, `capture-status`, `update-draft`), `extension/src/popup.tsx` (3s early draft, `persistDraft`)
- Plans @ `0c377b1` (repo `/Volumes/Abundance/Projects/plans`): `plans/Views/Events/EventListView.swift`, `retrySkippedScansAfterProUnlock`; `plans/Views/Onboarding/OnboardingView.swift` (persisted step); `plans/Services/ChatStore.swift` (`retry`)
- Society @ `e343cfd`: `lib/onboarding-store.ts` (persisted onboarding draft)
- Nomad @ `e882b80`: `src/views/chat/WizardChatScreen.tsx` (failed-send recovery, `pendingMessage`), `src/views/Community.tsx` (`handleAddEvent`)
- outout @ `802fca1`: `src/pages/Home.tsx` (`pendingDraft`)
- Bloomscroll @ `489cbfd`: `app/src/components/SupportChat.tsx` (`deliverBatch`), `extension/src/sidepanel/sidepanel.ts` (`prepareRunPage`, `resumePreparedBackup`)

---

## Salvage something when the smart path fails

**Use when:** a smart feature (extraction, AI, lookup) can fail, and there's a dumber local method that can recover some of the answer.

**What it does for the user:** a failed read still leaves them with a head start, never a blank form and an error.

### Behaviours

- When the server read fails, fall back to local parsing (for example, the URL slug often holds the title, date and venue).
- Keep the input they gave you (the link) whatever happens.
- Say which outcome they got: "filled what we could from the link" vs "couldn't read that one. kept the link, fill in the rest".
- Only accept unambiguous fallback data. Dates in a URL like `03-04` are ambiguous unless a known site's format settles it.
- A "paste link" button reads the clipboard and starts straight away. If the clipboard doesn't hold a link, say so ("no event link on your clipboard").
- Can't fetch the original image? Screenshot the tab and crop to where the image is on screen (outout extension).
- No event link? The button becomes "find event", a search for title + venue + date. With a link, the label follows the source: "get tickets" for ticket sites, "event page" otherwise (outout).
- Rate-limited with "we sent a code recently"? Move them to code entry with a countdown, since the code is probably already in their inbox (outout).
- `mailto:` fails because no mail app is set up? Show the address ("Write to info@forma.city"). That's a normal state, not an error (Society).

**Don't let extras block the action**
- Check-in is one tap. The photo is optional and comes after, so an upload can't fail the check-in (Society).
- If location verification isn't available, check in on the honour system rather than blocking (Society).

### References

- outout @ `802fca1`: `src/pages/ManageListPage.tsx` (`runExtraction`, `pasteLink`), `src/lib/urlEventRescue.ts`, `extension/src/image.ts` (`readClickedImage`, `captureImage`), `src/lib/eventLinks.ts`, `src/lib/authErrors.ts`
- Society @ `e343cfd`: `app/settings.tsx` (Help row), `app/place/[id].tsx`, `lib/queries/map.ts` (check-in)

---

## Pull the useful part out of messy input

**Use when:** people paste or share things that contain what you need, along with other stuff.

**What it does for the user:** they paste whatever they have, and the software finds the part it needs. They never trim, retype or reformat.

### Behaviours

- An invite arrives as a whole message. Paste the message and the code is picked out of it (Society).
- Social answers come in any form (labelled handles, `@name`, bare domains, full URLs). Parse them into deduplicated links with readable labels (backstage).
- Something shared as text that contains a link gets treated as the link (Plans share extension).
- ALL-CAPS poster titles (>70% capitals) are displayed in title case (Plans).
- Codes: strip everything but the digits (see "Hand off to the inbox and back").
- Nothing usable in the paste? Say what was expected ("No invite code on your clipboard.").

### References

- Society @ `e343cfd`: `app/(auth)/index.tsx` (`paste`, `extractInviteCode`)
- backstage @ `0f90b92`: `components/admin/social-links.tsx` (`parseSocialLinks`)
- Plans @ `0c377b1`: `ShareExtension/ShareViewController.swift` (`handleShare`), `plans/Views/Events/EventRow.swift` (`normalizedDisplayTitle`)

---

## One input fills many fields

**Use when:** several fields are really one fact (a venue is a name, a maps link and coordinates).

**What it does for the user:** they give one thing and the related fields fill themselves.

### Behaviours

- Saved shortcuts (frequent venues) set every related field at once.
- Pasting a source (a Google Maps link) derives the rest (coordinates). Debounce it (~500ms) and resolve server-side.
- Drop the result if the input changed while it was resolving.
- Fail silently. Manual entry stays available, and the user doesn't need to know a lookup was attempted.
- Known-good data beats derived data. A saved venue's stored coordinates skip extraction.

### References

backstage @ `0f90b92`: `components/admin/EventEditor.tsx` (`applyVenue`, the `locationUrl` resolver effect)

---

## Ask at the moment of need, then carry on

**Use when:** a task needs a permission or a piece of information that wasn't needed until now.

**What it does for the user:** the ask shows up in context, at the point it makes sense. Saying yes resumes what they were doing, without retyping.

### Behaviours

- Ask inside the blocked result itself (an inline "Share my location" in the chat reply), not upfront at launch.
- The control shows each state in place: the ask, then "Getting location…", then "✓ Location shared".
- On grant, resume the original task automatically.
- Push permission is asked for right after someone first marks an event "interested", the first moment a reminder has obvious value, never at launch (Society `lib/queries/events.ts` @ `e343cfd`).

### Caveat

Nomad resumes by sending a "[Location shared]" marker and relying on the model to retry the search. Per the philosophy ("let code handle lifecycle decisions"), a better version re-runs the blocked request in code.

### References

Nomad @ `e882b80`: `src/components/chat/WizardChatMessageList.tsx` (`needs_location`), `src/views/chat/WizardChatScreen.tsx` (`handleShareLocation`)

---

## Resume only what's worth resuming

**Use when:** "continue watching / listening / reading" lists, and resume positions.

**What it does for the user:** the resume list holds the things they'd actually want to resume, not every item they tapped once.

### Behaviours

- Leave out things barely started (<30s), nearly finished (>95%) and the one currently playing.
- Show at most two, most recent first, with time **remaining** ("12 min left") rather than time played.
- When resuming, rewind ~2s so they regain context. Start from the beginning if they'd heard <15s or >97%.
- Multi-part items continue to the next part automatically, from its start.

### References

Hoffman Tools @ `1356ceb` (repo `/Volumes/Abundance/Projects/hoffmantools`): `js/views/audio.js` (`continueListening`), `js/player.js` (`loadTrack` resume rule, `ended` auto-advance)

---

## Teach when needed, stop once learned

**Use when:** keyboard shortcut hints, coach marks, demos or any teaching scaffolding.

**What it does for the user:** help shows up when they hesitate and disappears once they've learned. They never dismiss tips by hand.

### Behaviours

- Don't lead with instructions. Show them only after a pause (4s in the Plans demo) and point at the physical buttons involved.
- When they do the real thing (take an actual screenshot), the demo advances on its own.

- Track each control separately.
- Count distinct **days** a control was used, not presses. Hammering a key in one sitting doesn't count as learning it.
- Retire the hint after 5 separate days. A daily user loses it in about a week, an occasional one over a few weeks.
- Persist progress. If storage is unavailable, hints simply stay.

### References

- Bloomscroll @ `489cbfd`: `app/src/screens/Detail.tsx` (`LEARN_DAYS`, `markControlUsed`)
- Plans @ `0c377b1`: `plans/Views/Onboarding/DemoScreen.swift` (`showHints`, screenshot notification)

---

## Setup finishes itself

**Use when:** onboarding involves steps outside the app (installing an extension, connecting something, granting access elsewhere).

**What it does for the user:** the app does the navigating, then notices when they're done. There's no "I've done it" button and no URLs to type.

### Behaviours

- One button opens everything they need: the bundled extension folder in Finder and Chrome's extensions page. Nobody has to know `chrome://` URLs exist.
- If part of that fails (Chrome didn't launch), the instructions change to cover the gap.
- Detect completion (the engine found the vault), show a short confirmation (~1.4s), then move on to the library automatically.
- Keep the manual route (pick a folder) available for edge cases.

### References

Bloomscroll @ `489cbfd`: `app/src/screens/FirstRunScreen.tsx` (`ExtensionButton`), `app/src/App.tsx` (`engine-vault-replaced` listener)

---

## Hand off to the inbox and back

**Use when:** email verification codes and magic links.

**What it does for the user:** they get from "check your email" to the code and back with the fewest steps possible.

### Behaviours

- Work out their mail provider from the email domain (Gmail, Outlook/Hotmail/Live, iCloud, Yahoo, Proton). Show "Open Gmail" next to "Resend code".
- Unknown domain: no button. A generic "open mail" that guesses wrong is worse than nothing.
- A "paste code" action reads the clipboard, strips everything but digits and verifies straight away if there are exactly 6.
- The code field supports OS one-time-code autofill and submits itself on the 6th digit. There's no Verify button to tap.
- Resend has a visible countdown ("Resend in 42s") with tabular numbers so it doesn't jiggle.
- "Use a different email" resets the flow in place.

### References

forma-society-app @ `e343cfd` (repo `/Volumes/Abundance/forma/forma-society-app`): `app/(auth)/otp.tsx` (`MAIL_PROVIDERS`, `openInbox`, `pasteCode`, `onComplete`)

---

## Small decisions

One-liners that don't need a full entry.

- **Opening the inbox is the acknowledgement.** No per-row read state. Mark everything read on the way *out*, so the unread dots last the whole visit (Society `app/notifications.tsx` @ `e343cfd`).
- **Publish stays tappable while incomplete.** Tapping it marks what's missing and scrolls to the first gap. Before that, a quiet "needs date, venue" note. Never a dead disabled button (Society `components/event-form.tsx` `submit`).
- **Write times like people say them.** A night out ending before noon the next day shows as "10pm – 2am" with no repeated date, and 00:00 reads "midnight" (outout `src/lib/format.ts` @ `802fca1`).
