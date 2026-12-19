Week 5 of learning Forward Deployed Engineering in public: designing the database.

This week I turned Fuel Finder's spec into tables: stations, riders, reports and confirmations, and how they connect.

A few decisions I had to think through:
→ A station's status isn't stored. It's worked out from the latest report, so it can't drift out of sync.
→ Confirmations get their own table, one row per rider. A simple counter can't tell you who confirmed, or stop the same rider confirming twice.
→ Bad reports are hidden, never deleted. We record who hid it, when and why.
→ Every time is stored in UTC and shown in Nigerian time. The whole product depends on "how long ago".

Biggest lesson: the database is the hardest part to change later, so design it on paper first.

Next: designing the API, the requests the app will send to the server.

#ForwardDeployedEngineering #LearningInPublic #BuildInPublic #DatabaseDesign
