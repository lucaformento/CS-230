# CS 230: Operating Platforms
**Luca Formento | Southern New Hampshire University**

## Artifacts
- Software Design Document – Draw It or Lose It (The Gaming Room)

---

## Reflection

**Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?**

The Gaming Room is a game development company that wanted to expand their existing Android game, Draw It or Lose It, into a web-based application accessible across multiple platforms. The core requirements were to support multiple teams and players per game session, enforce unique names across games, teams, and players, and manage all game state through a single shared service instance in memory. The design also needed to account for a distributed environment where clients on Windows, macOS, Linux, and mobile devices could all participate in the same game session through a browser, without requiring a platform-specific installation.

**What did you do particularly well in developing this documentation?**

The section I executed best was the Evaluation table and the Recommendations section. The platform comparison forced a clear, structured analysis of Mac, Linux, Windows, and mobile across server, client, and development tool dimensions rather than just listing pros and cons loosely. In the Recommendations section, I made sure every point connected back to the client's actual requirements rather than giving generic advice. The memory management and OS architecture sections in particular went beyond surface-level descriptions to explain how Linux, the JVM, and the application layer interact in a way that directly applies to Draw It or Lose It.

**What about the process of working through a design document did you find helpful when developing the code?**

Writing the domain model section before touching any code forced me to think through the relationships between classes before committing to an implementation. Defining Entity as the base class and identifying how GameService, Game, Team, and Player related to each other in the UML diagram made the actual Java code much more straightforward to write because the structure was already decided. The design constraints section was also useful — explicitly writing down that only one GameService instance could exist in memory made the singleton pattern an obvious choice rather than something I had to figure out mid-development.

**If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?**

I would revise the System Architecture View section. In its current form it is fairly brief and describes the logical direction without a supporting diagram. If I were to improve it, I would add a visual architecture diagram showing the separation between the browser-based client layer, the Linux application server, and the database layer, with labeled connections for HTTPS, WebSocket, and JDBC. A visual would make the architecture immediately clear to a new developer joining the project, which is one of the primary purposes a design document is supposed to serve.
