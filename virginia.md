# Rescue Squad US test build: privacy statement

*Applies to: the Rescue Squad **US test build** for invited testers in Virginia, distributed through Apple TestFlight.
Last updated: 2026-12-23.*

**This is a test build. It is not an emergency service, and it never calls 911 for you.** For a real emergency, call
911 yourself. The emergencies in it are pretend; the locations are real.

Rescue Squad is operated by Rupesh Silwal, a sole proprietor in Virginia. We do not share mobile numbers or
text-message consent with third parties for marketing or promotional purposes.

## What we collect

- **Your account:** your name, phone number, area (county or city) and role.
- **Your location:** where you are when you ask for help, and your position about every 30 seconds until the request
  ends (not if you have turned location sharing off); while you are on call as a responder, your position sampled
  over time.
- **Practice entries:** anything entered during a practice request (the patient's details, a complaint, vital signs,
  treatments given), and voice notes you record.
- **Your responder details:** the tier you choose, a display name and an ambulance number if you give one; and any
  defibrillator (AED) you add: its photo, location and who added it.
- **A push token:** a code from Apple or Google that lets the server wake your phone when a request is offered to you.
- **Study records:** answers to questionnaires you choose to fill in, your consent choices, and your enrolment in the
  test.
- **Practice triage records:** for each practice request, what the server's automatic triage would have advised: an
  alert level, the kinds of responder and the actions it would suggest (including "call 911"), and its reasons. It
  acts on nothing, calls no one and is shown to no tester; the test team reads it to check the triage.
- **An access log:** who on the test team opened which record, and when.

## Who sees it

- **Testers on call near you who are offered your request** see your first name, your area and roughly how far away
  you are, before anyone accepts.
- **The tester who accepts your request** also sees your exact location and phone number, and can call you in the
  app; while they come, you see their position, to within about 500 metres. Testers are invited by name; the app is
  not offered through a public link.
- **If you ask for help without an account**, the phone number you type (if any) is shown to the tester who accepts.
- **The test team** can read the test server. Team members acting as dispatchers or emergency-department staff see
  every on-call tester's position and the practice requests; these roles are given to named team members only, never
  to testers.
- **Your sign-in code** is sent by text message to the number you enter, through Amazon Web Services (AWS End User
  Messaging SMS), which receives your phone number and that text only to deliver it. Until text messaging is switched
  on for this server no text is sent: the code is written to the server's own log, with all but the last four digits of
  your phone number hidden, and the test team gives it to you; anyone who can read that log can see it. Once texting is
  on, the code is no longer written to the log. **Numbers
  in the made-up range 555-0100 to 555-0199 are never texted**, now or then: their code is written to the server's log
  as above, and the team reads it to you. Team members running a study can see a tester's code either way; with it
  they could sign in as that tester.
  If the test team invited your own phone number, team members running the study can see the sign-in code waiting for
  your number, and read it to you only by calling or texting that number back, never to anyone else who asks. A team
  member's own number, and a number whose invitation was withdrawn, is never shown.
- **Apple's app reviewer** may use a test account during review.
- **Apple TestFlight**, which delivers this build. When you send feedback from TestFlight, your screenshot and comments
  go to the test team through Apple, and if the app crashes, a crash report does too. Make sure no patient shows in a
  screenshot. If you were invited by email, the test team sees your name and email address in TestFlight. Apple's own
  handling of this data is set by Apple's privacy policy.
- **Nobody else.** No hospital or emergency service receives this data. The app sends nothing to analytics or
  advertising services, and no request details go through Apple's or Google's push services.
- **Apple and Google push services** (once the test server has its push keys; not yet): if you are on call and a
  practice request is offered to you while the app is closed, your phone gets the fixed alert "New help request.
  Open the app." through Apple or Google. They learn that your phone was woken at that time, nothing about the
  request. If your phone does not acknowledge the offer, one text message, "Rescue Squad: New help request. Open the
  app. Replies are not monitored.", may follow, but on this test server **only to a phone on the test team's drill
  list**: any other tester gets no alert text, and with no list no alert text is sent at all. **And only if you turned
  on "Text me if I miss an alert" in the app**: it is off until you turn it on, and if the server cannot tell whether
  you turned it on, no text is sent. It is sent through Amazon Web Services (AWS End User Messaging SMS), which
  receives the phone number and that fixed text for that purpose and nothing else. Nobody reads a reply to it: do not
  text back for help; in a real emergency, call 911 yourself.

## Where it is kept, and for how long

- On the Rescue Squad test server, hosted by Amazon Web Services (Amazon Lightsail) in its US East (N. Virginia)
  region.
- Location history from being on call is reduced to 5-minute points after **14 days** and deleted after **30 days**.
  Voice notes are deleted after **14 days**. The access log is kept **30 days**.
- The server's own log (which holds the sign-in codes written there, above) is not kept for a set number of days: it
  is rotated by size, and only the newest 50 MB is kept. It is erased with the server.
- Encrypted backups on the server are deleted after **14 days**.
- **30 days after a practice request ends, your name and its exact location are removed from it.** Questionnaire
  answers, consent choices, practice triage records and records that a request was offered to your phone are kept, without your name once you
  delete your account, until the server is erased.
- **An invited phone number** is kept only while its invitation is open: withdrawing the invitation, or deleting your
  account, removes the number from the invitation record at once; who sent the invitation and when stays until the
  server is erased. The access log records an invitation or a withdrawal with a one-way code of the number, not the
  number, for 30 days. Your "Text me if I miss an alert" choice is kept with your account and removed when you delete
  it.
- **When US testing ends, the test server and its backups are erased.**

## Your choices

- You can stop sharing in Settings; what you already sent stays until the dates above.
- You can delete your account in Settings; it removes your name and phone from your account and signs you out.
  Copies on past practice requests are removed at the 30-day point.
- You can turn alert texts on or off at any time with "Text me if I miss an alert" in the app; it starts off.
- You can stop text messages by replying STOP to any of them. After that no text from the number you replied to
  reaches you; the app tells you on the on-call card when alert texts no longer reach you.

## Contact

Questions: poet-rage-upturned@duck.com.
