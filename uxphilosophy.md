# wizard application flow // chatbot/agent behaviour
- Preserve momentum. Never make people repeat information or restart
    when the system can safely continue.

  - Recover silently. If one identification method fails but another
    succeeds, continue normally. Surface errors only when the user must
    act.

  - Use familiarity, not performative personalization. Remember objective
    facts and practical state, but don’t paraphrase someone’s personality
    or resurface intimate old messages.

  - Keep conversations natural while making important state
    deterministic. Let the model understand and respond; let code handle
    identity, completion, permissions, opt-outs, and lifecycle decisions.

  - Minimize ceremony. Don’t introduce verification, confirmations,
    fields, or explanations unless they prevent a real problem.

  - Make exits easy but intentional. Cancellation and opting out should
    be simple, while avoiding accidental triggers from ordinary language.

  - Respect the channel. SMS should feel useful and expected, not noisy.
    Automate recurring notifications elsewhere and reserve texts for
    high-value interactions.

  - Optimize for the real outcome. Completion matters, but not at the
    expense of gathering enough information to select strong attendees—
    and acceptance only matters if people ultimately show up.

  The recurring pattern is: continuity without creepiness, intelligence
  without unpredictability, and safeguards without making users
  experience the safeguards.

# bloomscroll

• your philosophy is attention-conserving UX:

  > show the essential answer immediately, keep it where the user is already
  > looking, and make every interaction add new information rather than
  > reveal information that should have been visible already.

  the recurring principles are:

  - no hunting: open on the exact slide, timestamp, or matched words
  - no duplication: never repeat labels or content the user can already see
  - spatial stability: do not move information and make the eyes chase it
  - progressive disclosure: default state is complete; hover adds only
    genuinely new context
  - quiet control: best-ranked results first, with optional filters rather
    than forced categorisation
  - hidden machinery: the app absorbs retries, ranking details, and technical
    complexity
  - proportionality: no UI, code, or recovery system without demonstrated
    user value
  - density with purpose: empty space and extra chrome must earn their place

  it is not minimalism for its own sake. it is eliminating avoidable
  cognitive and physical work.

# Plans - web - attentive hospitality.
An app should behave like a thoughtful host. It prepares the obvious
  things, remembers what it already knows, anticipates the common choice,
  and stays out of the way. It does not make someone explain themselves
  twice.

  You value reduced effort over superficial minimalism. A cleaner screen
  is not better if it adds another tap. Common actions should be visible
  and ready. Rare situations can wait quietly nearby.

  You want interfaces to communicate through shape, position, grouping,
  and familiar behavior before reaching for words. Controls should look
  tappable. Related actions should sit together. Values should explain
  themselves. Copy should appear only when it answers a real question.

  You want technology to absorb complexity on behalf of the human:

  - infer the end date;
  - preserve the duration;
  - choose a useful default;
  - compress the photo quietly;
  - remember previous choices;
  - prevent impossible states;
  - recover without losing work.

  Native behavior matters when it gives people something familiar and
  reliable. Custom behavior earns its place only when the native
  experience is genuinely worse.

  You want apps to respect attention. Every label, decision, interruption,
  and tap has a cost. The interface should spend that attention only when
  the person’s judgment is actually required.

  The feeling you’re aiming for is:

  > “Of course. That’s exactly what I expected.”

  People should feel calm, capable, and understood. They should never feel
  like they are completing paperwork, configuring software, or learning
  the designer’s mental model. They should feel that the app is keeping up
  with them.

  The delight is not decoration. It is the quiet relief of something
  requiring less effort than expected.

- - - 

make the interface predictable enough that users don’t have to think about the interface.

do mechanical work for the users.

Remove anything that wastes attention, but keep the explicit cues people need to act confidently—even when tired or distracted.

ask in the person's terms, not the system's. offer answers ("tonight", "3 days"), not parameters (hours, units, sliders).

motion must explain something (cause, continuity or state), and its physics should match what it's pretending to be. lights switch on, cards spring, sheets settle.
