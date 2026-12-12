# Interface craft

When building or reviewing an interface, find the details below that apply to the work. Check them in the running interface where possible. Keep an existing treatment that already achieves the intended effect.

## Type and numbers

**Timers, counters and tables.** Tabular figures give each digit the same width. Use them where numbers change in place or people compare rows. On the web, use `font-variant-numeric: tabular-nums`. Right-align comparable amounts and keep precision consistent. Leave numbers in prose proportional.

**Check** the actual font with 11:11 and 08:08. Then try 100 → 99. Equal-width digits alone can't prevent that second shift. Reserve enough room for the largest expected value if neighbouring controls would move.

**Long labels.** Let the text that distinguishes two choices survive first. If filenames share a long prefix, preserve the meaningful endings. If a title is the only way to identify an item, give it another line before truncating it.

**Check** with two almost identical names, larger text and the narrowest supported layout. Can you still tell which one to open without opening either?

## Shape and spacing

**Optical alignment.** An icon can be centred inside its box and still look off-centre because its visual weight sits to one side. Compare play, pause and replay inside the same button. If one feels misplaced, adjust the artwork inside its box. Keep the button and its tappable area fixed.

**Nested corners.** When one rounded edge follows another at a uniform distance, give the curves a common centre. Subtract the distance between the edges, including any border, from the outer radius. A 20 px outer radius with a 1 px border and 7 px padding gives a 12 px inner radius. Stop at zero. Independent controls inside a large panel can keep their own shape.

**Grouping.** Make the gap between a label and its value smaller than the gap to the next pair. Try removing the enclosing lines. If the relationships disappear, fix the spacing before adding the lines back.

## Surfaces and images

**Edges.** Check a white image on a light background and a dark image on a dark one. When the boundary matters and disappears, try a faint inner outline. Leave intentional edge-to-edge imagery alone.

**Loading.** Reserve the image's shape before it arrives. Keep the crop steady as the sharp version replaces the preview. When a person replaces a photo, a slow load of the previous one must never win.

**Check** with a slow connection. Start reading the line below an image while it loads. You should finish the line without having to find it again.

## Controls and focus

**Small controls.** Give small icons a generous tappable area without enlarging the artwork. Try the edges of adjacent controls. Each should have a clear boundary and a tap should activate only one.

**Press feedback.** A press should register immediately, even when the result takes time. A native pressed state or a change in fill may already do the job. Keep the label and surrounding controls steady through busy, success and retry states.

**Hover and tooltips.** Let highlights keep up with a quick sweep across a menu. Delay the first tooltip so passing through stays quiet, then show neighbouring tips immediately while someone explores a toolbar. Make essential information available by touch and keyboard too.

**Keyboard focus.** Make the current control easy to locate. When a dialog closes, return focus to the control that opened it. If the action removed that control, choose the next useful place, such as the following row after a deletion.

**Check** by completing the task without a pointer. Then try it without hover. Watch for hidden actions, disappearing focus and extra steps that only one input method pays for.

## Motion

**Frequency.** Repeated actions like stepping through search results should keep pace with the input. Hold an arrow key down and release it. The highlight should stop with you.

**Origin.** If a menu grows out of a button, anchor the motion to the edge nearest the button. Check near the bottom of the screen where the menu may open upwards. A centred dialog has no such attachment.

**Interruption.** Reverse a switch or close a sheet halfway through opening it. The movement should continue from its current position without jumping, finishing the old action first or leaving an invisible layer blocking input.

**Reduced motion.** Respect the device preference. Remove unnecessary travel and zoom while preserving clear feedback about what changed. Check that the final state is understandable even with all animation disabled.
