# UX philosophy

## 1. Philosophy

I want using my software to feel like being made love to by a generous lover. There's pleasure in having someone anticipate what you want, pay attention to how you respond and adjust without making you explain yourself twice.

**Optimise for total human effort.** A cleaner screen that adds a tap just to reveal what someone needs is a regression. A tap that lets them catch a mistake before sending an invitation to 200 people can be a kindness.

Show essential information immediately, where people are already looking. Keep it there. Every interaction should take them somewhere useful.

Do the mechanical work for people. Infer, remember, calculate, prepare and recover quietly wherever safe. Ask when their judgment matters.

Offer choices in the person's terms. Communicate through shape, position and grouping before adding explanatory copy.

Every label, interruption, control, animation and layer of code should earn its place. Keep the cues people need to act confidently when tired or distracted.

Motion should explain cause, continuity or state. Its physics should match what it represents. Lights switch on, cards spring, sheets settle.

The feeling to aim for is quiet relief. “Of course. That's exactly what I expected.”

## 2. Design reasoning

**For agents:** Apply this when building something new or improving an existing flow. Start with what the person came to do. Walk through it one interaction at a time, including the moments between screens. Reason from the person’s circumstances, especially when familiar conventions and a helpful guess point in different directions.

### What work is left for the person?

Picture a specific person arriving with something in hand and somewhere to get to. What do they already know? What have they already told us? What will they have to find, remember, decide, type, calculate, wait for or check?

Try doing that work for them. In Plans, someone with a flyer can paste it directly. The app can compress the image, read the date and venue, and leave only the missing details to fill in. If reading fails, they still have the flyer in place.

Look beyond the last button. In Wizard, a short application is worthwhile only if it still gives the host enough information to choose attendees who will actually show up.

### Where should this control start?

Decide separately **what's selected**, **what's in view** and **how the options are ordered**. A good guess about one tells you surprisingly little about the others.

- **Country.** Someone scanning an alphabetical list knows how to find their way from A to anywhere. Starting at Afghanistan is fine. Opening halfway down at a guessed country makes them work out where they've landed and which way to scroll. Keep the familiar order and starting point. If they've already given you their country for this purpose, fill it in so they can skip the list entirely.
- **Time.** Someone planning dinner is likely adjusting around an hour. Open the picker around 7 pm so 6:30 and 7:30 are close at hand. Midnight is where the clock rolls over. That alone gives it no claim on the starting position. If the invitation says 8 pm, use 8 pm.
- **Unknown time.** When importing a flyer with no time, keep the event's time unknown. The picker can still open around 7 pm. Dismissing it without choosing must leave the time unknown.

Ask how people will find their answer and what happens if you're wrong. Prefer familiar native behaviour where it serves that strategy. Change it when you can name the work the change saves, including for someone who wants a different answer.

### What should follow from their action?

- Offer answers people think in, like “Tonight” or “3 days”. Work out the exact end time. When they move an event, preserve its duration, including across midnight.
- Let suggestions follow the facts they're based on until the person takes over. If they deliberately cleared a field, it's spoken for. A late lookup must leave it alone.
- Remember useful facts and unfinished work. Avoid performing familiarity by resurfacing intimate messages. In conversation, let the model understand language and let code enforce identity, permissions, opt-outs and completion.
- Ask for access when the benefit is apparent. Once granted, carry on with the action that prompted the request. Make declining, cancelling and opting out easy and deliberate. Reserve interruptions like SMS for things people expect and value.
- Recover quietly when the outcome is unchanged. If someone needs to act, keep their work, show what remains and let them fix it right there.

### What should the eye find first?

Decide which answer or action deserves the most attention. Keep common actions visible and recognisable. Group related things more closely than unrelated things. Use spacing and a small number of type styles before adding another frame, stroke or shadow.

In Bloomscroll, a result shows the words that matched. Opening it lands on the exact slide or timestamp. Hover can add context. Nobody has to hover to learn why the result is there. Rank useful results first and leave filters nearby for people who need them.

Watch what happens as content arrives. Keep the thing they're reading in place and the control they're reaching for under their finger.

## 3. Review

Before finishing, walk the actual flow where possible. Start from the place a person would enter it. Check each control's first state, the response to using it and where it leaves them next.

1. **Take the common path.** What could they skip if the software used what it already knew? Look for the first unnecessary pause, search, calculation or reach.
2. **Choose something unexpected.** How much work does a wrong guess create? Can they find the alternative, change their mind and trust the change to stick?
3. **Interrupt the flow.** Go back, reopen it, let a late result arrive or make a step fail. What do they have to repeat? Can they tell what succeeded?
4. **Look again while distracted.** Is the essential answer visible? Is the next action obvious? Can they see the consequence before committing and tell what changed afterwards?

Fix the avoidable work you find. If two designs compete, choose the one that makes the whole task easier, including the effort of noticing and correcting a mistake.
