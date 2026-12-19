Week 3 of learning Forward Deployed Engineering in public: still no code, but this week finally felt like engineering.

I turned two weeks of rider research into an MVP spec for Fuel Finder, the tool I'm building for keke and okada riders in Ughelli.

What went into it:
→ 5 features in, 7 deliberately left out. No map: a simple list is lighter on cheap phones and data.
→ User stories with acceptance criteria, so "done" is something you can test, not an opinion.
→ Trade-offs written down with reasons. Riders can view without signing in, but must sign in to report.
→ A "fuel dey" report goes stale after 3 hours, unless another rider confirms it.

The lesson that hit hardest: what the user taps and what the system records are different things. I mixed them up in my first draft. A rider only taps "fuel dey" or "no fuel". Who reported it, when, and how many others confirmed it, the system records by itself. That split is where database design begins.

Next: architecture. This spec becomes my database and API design.

#ForwardDeployedEngineering #LearningInPublic #BuildInPublic #SoftwareEngineering
