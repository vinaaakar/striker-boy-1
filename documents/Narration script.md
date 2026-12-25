# Narration script

25 chapters, 17 min 28 s. Voice: synthetic and temporary (Kokoro, a blend of three voices, Apache 2.0). It is not a copy of any real person.

## 1. The Journey Begins

- 0:05  Every story begins somewhere.
- 0:15  This one begins in the south of India.
- 0:26  In Tamil Nadu. In Dindigul.
- 0:35  At PSNA College of Engineering and Technology.
- 0:47  Final year. One chapter was about to end.
- 0:56  And one question was still open.
- 1:01  So, what’s next?

## 2. Final Year

- 0:02  Classrooms, corridors, computer labs. This is the world of an engineering student.
- 0:13  And in the final year, the future comes closer.
- 0:22  I wanted to explore what I could create, and not only what job I could get.

## 3. Something of His Own

- 0:02  I did not want to simply wait for an opportunity.
- 0:10  I wanted to build something of my own.
- 0:21  The question was, what?

## 4. Searching for an Idea

- 0:10  At night, in the hostel, I started exploring ideas.
- 0:17  Different possibilities. Different technologies. Different problems, waiting to be solved.
- 0:27  Every idea opened another door.
- 0:32  But I was still searching for the one that truly interested me.

## 5. The Discovery

- 0:02  Then I discovered something fascinating.
- 0:08  Researchers who look for weaknesses in software, so that they can be fixed.
- 0:16  Bug bounty hunting.
- 0:22  Curiosity, used to protect people.

## 6. Understanding Bug Bounty

- 0:02  It works because of trust.
- 0:06  An organization invites researchers in, and sets the limits.
- 0:13  These systems, you may test. Those, you may not.
- 0:21  And whatever you find, you report it privately, so that it can be fixed.

## 7. The Research Process

- 0:02  The more I learned, the bigger the picture became.
- 0:08  Which systems exist? What is allowed? How does this API behave? What does the code say?
- 0:20  Finding a vulnerability is only one part of a much bigger research process.

## 8. Too Many Tools

- 0:02  One tool to look things up. Another to test. Another for notes.
- 0:10  A browser here. A terminal there.
- 0:16  I began noticing how many separate tools and workflows were involved.

## 9. Fragmented Workflow

- 0:02  Notes in one place. Evidence in another. The scope in a third.
- 0:12  Every piece matters.
- 0:17  But nothing holds them together.

## 10. The Problem

- 0:04  This was the gap I noticed.
- 0:10  The problem was not simply a lack of tools.
- 0:16  It was the fragmentation of the research workflow.

## 11. The Question

- 0:05  I started wondering whether artificial intelligence could help.
- 0:13  Can AI help coordinate security research, while preserving authorization and human control?
- 0:24  Without replacing the researcher. Without deciding what is allowed.

## 12. The Concept

- 0:02  What if everything met in one place?
- 0:08  The scope. The plan. The evidence. The report.
- 0:18  With AI helping to connect them, and clear limits around it all.

## 13. Designing the System

- 0:02  An idea is only a start. It needs a structure.
- 0:09  What plans the work? What does the work? What is never allowed to happen?
- 0:21  So the limits are part of the design, and not an extra at the end.

## 14. Building the Idea

- 0:02  Then the idea had to become software.
- 0:08  Architecture. Code. Tests. And then again.
- 0:17  One part, and then the next.
- 0:24  Until the question began to have an answer.

## 15. STRIKER BOY

- 0:12  This is STRIKER BOY.
- 0:22  It began with a question.
- 0:27  Now, let me show you what it became.

## 16. Meet STRIKER BOY

- 0:02  It is a local desktop platform, for authorized security research and bug bounty workflows.
- 0:11  It runs on your own computer.
- 0:16  It helps you plan, keep to the scope, collect evidence, and prepare a report.
- 0:26  It assists. The decisions stay with a person.

## 17. Six Specialist Categories

- 0:02  Inside, the work is divided between six specialists.
- 0:08  Reconnaissance maps what is there.
- 0:14  API Security checks who is allowed to reach what.
- 0:21  Source Code Analysis reads the code for risky patterns.
- 0:28  Web Application Security studies how a site behaves.
- 0:35  Injection Research checks how input is handled, within limits.
- 0:42  And Independent Validation repeats a result, and looks for an innocent explanation.
- 0:50  One orchestrator calls on each of them when a mission needs it.

## 18. The Research Engine

- 0:02  The engine begins with a plan.
- 0:06  AI helps to draft the steps, and to suggest what is worth checking.
- 0:13  Those suggestions are hypotheses. They are not findings.
- 0:20  A graph links each one to what was actually observed.
- 0:26  A separate part handles scheduled research. Jobs wait in a queue, and a worker takes them in turn.
- 0:37  The AI can run locally, through Ollama, or through a compatible provider that you choose.

## 19. Mission Workflow

- 0:02  Let us follow one mission.
- 0:06  You choose a programme.
- 0:10  The scope is checked. Then the authorization.
- 0:17  Only then does the research begin, inside fixed limits.
- 0:24  What it observes is kept as evidence.
- 0:29  The evidence is organized into findings.
- 0:35  And the path ends here, with a person who reviews it.
- 0:43  Nothing is sent to anyone automatically.

## 20. Security First

- 0:02  Testing without permission is not research.
- 0:07  So a request must pass every gate. Is the target in scope? Is the programme recorded as eligible and verified?
- 0:17  The number of requests is limited, and redirects are checked again.
- 0:24  Practice work stays inside a local lab.
- 0:29  Unrestricted live scanning is not enabled.
- 0:35  And one limitation must be said clearly.
- 0:39  Some older programme records can still pass without a human verification record.
- 0:47  So “verified” does not always mean that a person checked it recently. That gap is still open.

## 21. Evidence and Findings

- 0:02  When something looks unusual, it is recorded.
- 0:07  Sensitive details, such as passwords and tokens, are masked.
- 0:14  The evidence gets a digital fingerprint, so that a change can be noticed.
- 0:21  Then it is linked to a finding.
- 0:27  But a finding is not yet the truth.
- 0:32  Not every one of them has been confirmed by a person. That is why review matters.

## 22. The Application

- 0:02  This is the application itself.
- 0:06  Home, where you choose what to do.
- 0:12  Research, where a mission is described.
- 0:18  The Research Engine. Network research is switched off until a person turns it on.
- 0:27  Findings, where evidence is examined.
- 0:32  And Reports, which are drafts for a person to review.
- 0:39  These are real screens, from an earlier build.

## 23. Technology Architecture

- 0:02  This is how it is built.
- 0:06  Electron makes it a desktop application. React and TypeScript draw every screen. Vite builds the interface.
- 0:17  SQLite keeps the data in a local file.
- 0:23  The research engine and the scope rules sit between the AI and the network.
- 0:31  Ollama can run a model on this computer. And n8n workflows are optional.
- 0:39  The solid parts are implemented.
- 0:43  The open frames are partly done. Signed human approval is one of them.
- 0:51  And the outlines are plans. Nothing more, yet.

## 24. The Bigger Vision

- 0:03  There is more ahead.
- 0:08  One guided view of a whole mission. More specialists. A simple installer.
- 0:18  These are plans, and not features.
- 0:23  But the direction is clear. Research that stays connected, and stays responsible.

## 25. It Began with a Question

- 0:05  It started with a final-year student, and one question.
- 0:18  Every meaningful innovation begins with a question.
- 0:25  STRIKER BOY began with one.
