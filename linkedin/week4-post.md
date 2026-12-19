Week 4 of learning Forward Deployed Engineering in public: Phase 2, architecture.

With the MVP spec done, I've started on how Fuel Finder's pieces will talk to each other:

→ The rider's phone (the client) sends requests. It's never trusted, because anyone can fake what a browser sends.
→ The server checks who's asking, validates the input and applies the rules, like "a fuel report is old after 3 hours".
→ The database remembers everything. Supabase Auth proves who each rider is, so nobody types their own name.

The idea that stuck with me: every rule that matters lives on the server. The app can check things for speed, but the server decides.

Next: designing the database tables behind every "fuel dey" report.

#ForwardDeployedEngineering #LearningInPublic #BuildInPublic #SystemDesign
