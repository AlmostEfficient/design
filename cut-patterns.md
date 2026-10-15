# Cut patterns

Candidates from the UX audit that didn't make it into `patterns.md`, and why. Kept so they don't get re-proposed, and so the borderline ones can be promoted later.

**The bar:** a pattern makes the software do work the user would otherwise do (predict, infer, carry over, chase), in a way a decent dev wouldn't do by default, and the move transfers beyond one app. Correct engineering doesn't count on its own.

---

## Worth reconsidering

**Door scanner auto-pause.** backstage, `components/admin/check-in-client.tsx`
The QR check-in screen keeps the phone awake while scanning, then pauses itself after 45s with no scans and releases the camera, torch and wake lock. Staff never think about the battery. The rest of the scanner (once per 3s for the same code, one scan at a time, green/red flash, torch toggle) is operational correctness.
*Promote if:* you build another camera or scanner flow.

**Crop conversion when switching format.** Plans, `plans/Views/Events/SharePreviewSheet.swift` (photo rail aspect toggle)
The first time you flip a share poster from story (9:16) to square, the square crop is worked out from your story crop so the subject stays framed. You don't crop twice.
*Promote if:* you have more multi-format export flows.

---

## Good engineering, but expected

**Applications review.** backstage, `components/admin/applications-client.tsx`
Opening an application collapses the sidebar, and closing it restores the sidebar. `j`/`k`, `[`/`]` and the arrow keys step through the list, Escape closes, and the keys are ignored while typing. A conversation you've already seen shows straight away while it refreshes in the background.
*Why cut:* well-built power-user tooling, but it's what Linear and Gmail train you to expect.

**Status change updates everything at once.** backstage, same file (`handleInlineStatusChange`, `optimisticPipelineCounts`)
Accept or reject updates the row, the open detail and the pipeline counts instantly, and reverts all of it if the save fails.
*Why cut:* an optimistic update done properly. Correct, but not an insight.

**Download button.** Hoffman Tools, `js/downloads.js`
One round button per track: tap to download, a progress ring (percentage, or MB when the size is unknown), tap to cancel. A half-finished download never shows as saved. Failures turn it into retry, with a specific reason ("Not enough space. Remove a download, then retry.").
*Why cut:* every part of it is what a download button should do.

**Photo swap hygiene.** Plans, `SharePreviewSheet.swift` (`importPhoto`, `assignImportedPhoto`)
Picking photo B quickly after A means A's slow load can't land on top of B. A blurry preview comes first, and the sharp version replaces it without resetting your crop.
*Why cut:* race-condition hygiene. The crop conversion (above) is the part worth keeping.

**RSVP dialog.** outout, `src/components/JoinDialog.tsx`
It prefills the name you used last time. Saving closes the dialog immediately ("[host] will see you're coming") without waiting for the server. If the host deleted your RSVP on their side, editing it recreates it and fixes the count.
*Why cut:* the prefill is "don't ask twice", already in `uxphilosophy.md`. The rest is failure recovery.

**Picked photos jump the queue.** Plans, `plans/Views/Events/EventListView.swift` (`processPickedImageQueue`)
Photos you pick by hand are scanned before the background auto-scan, without cancelling a scan already running.
*Why cut:* correct prioritisation, but expected. The other half (re-queueing skipped scans after upgrading) is in `patterns.md` under "Interruptions don't cost work".

---

## Conventional good practice

**External RSVP disables capacity.** backstage, `components/admin/EventEditor.tsx` (Capacity & Registration)
An external RSVP link greys out capacity, waitlist and approval, with "Handled by the external RSVP page."
*Why cut:* standard form design.

**Live phone preview.** backstage, `EventEditor.tsx` (`EventAppPreview`)
On wide screens, a phone mockup beside the form shows the event as members will see it, with a List/Detail toggle.
*Why cut:* a common CMS feature.

**Limited photo access.** Plans, `plans/Views/Onboarding/PermissionRequestScreen.swift`
With iOS "limited" access, Plans explains that auto-scan needs full access, lets you finish anyway, offers Settings, and rechecks when you come back.
*Why cut:* good iOS permission handling, but expected.

**Install prompt.** Safeset, `src/InstallPrompt.jsx`
Appears only after you've opened a substance. It adapts to the platform: one-tap install on Android, share-sheet instructions on iPhone Safari, and "open in Safari first" inside Instagram's browser. "Not now" hides it for the visit.
*Why cut:* PWA best practice. The in-app browser detection is a nice touch, not enough for an entry.

**Remember the calendar app.** Nomad, `src/lib/calendar.ts` (`addEventToCalendar`)
The first "add to calendar" asks Apple or Google, and later ones go straight there.
*Why cut:* remembering a choice is generic. The date inference from the same file is in `patterns.md` under "Do the calendar arithmetic".

**Scroll restore.** Bloomscroll, `app/src/screens/Results.tsx`
Going back from a result restores how many results were loaded and your scroll position.
*Why cut:* users already expect this, since browsers do it by default. Showing why each result matched is in `patterns.md` under "Open exactly where the match is".

---

## Different category

**Progress pill pacing.** Plans, `plans/Views/AutoScanPillView.swift`
The floating "found 12 → scanning → done" pill holds each state for about a second so it's readable, even when the scan is instant. Landing mid-scan shows "found N" first.
*Why cut:* about legibility, not saving work. Belongs in a motion and feedback section if one starts.

---

## Too specific to one product

**Dose timer.** Safeset, `src/SubstanceScreen.jsx`, `src/App.jsx`
"I just dosed" starts a time-since counter. "Dosed again" adds another dose, there's undo, and it survives reloads. The copy says "so you can forget the clock math."
*Why cut:* good thinking for the product, but the transferable part (timestamp plus elapsed time) is too thin.

**Calendar subscription.** Nomad, `src/hooks/use-calendar-feed-actions.ts`
Subscribe once instead of exporting each event: `webcal://` for Apple, Google's account chooser for Google, copy-link fallback, and "Reset link" if it leaked.
*Why cut:* a product decision, not an interface behaviour.

---

## The audit's small decisions

The audit also listed ~100 small decisions across the nine apps. They were checked on 2026-10-15. About 30 were promoted into `patterns.md`. The rest were expected behaviour (optimistic updates with rollback, discard guards, scroll restore, permission repair), debug-only screens, or too specific to one product (festival clash checks, dose locks, map clustering, grain tuning).
