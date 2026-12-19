Week 6 of learning Forward Deployed Engineering in public: designing the API.

This week I wrote the contract between Fuel Finder's app and its server: every request, what it sends, and what comes back.

A few things I learned:
→ The whole MVP needs just 7 endpoints. There's no "dispute" endpoint: a dispute is simply a new report with the opposite answer.
→ 401 and 403 aren't the same. 401 means "I don't know who you are". 403 means "I know who you are, and the answer is no".
→ The rider never sends who they are. The sign-in token proves it, so nobody can report as someone else.

The one that matters most in Ughelli: weak networks. A rider taps "No fuel", the server saves it, but the reply gets lost. The phone thinks it failed and sends it again. So every report carries a unique ID from the phone, and the server saves it only once.

Send it twice. Save it once.

Next: authentication, how riders sign in.

#ForwardDeployedEngineering #LearningInPublic #BuildInPublic #APIDesign
