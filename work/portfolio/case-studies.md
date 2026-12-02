# North Star — Portfolio Case Study

## Voice Card

Curious, technical, direct, hands-on, honest, playful.

## North Star: Making Hidden Cyber Threats Easier to See

### The Problem

I have been interested in cybersecurity for a long time. One thing that always fascinated me was how much activity happens online without being visible to the average person. Threats can exist in public reports, security advisories, malicious URLs, leaked information, and discussions across the internet, but finding and understanding those signals is not always straightforward.

I wanted to build something that made threat intelligence more accessible. Not just another dashboard displaying information, but a platform that could help people understand what they were looking at and give other builders a useful source of structured intelligence to work with.

North Star began as a hackathon project and an opportunity to explore a field I genuinely enjoy. I have always liked combining cybersecurity with AI because it brings together two things I find interesting: understanding how systems can be attacked and using technology to make sense of complex information.

### What I Built

North Star became a federated threat-intelligence platform designed to collect, organize, classify, and share security-related information across multiple organizations.

I approached the project as a full-stack system rather than treating it as an isolated machine-learning experiment. The idea was to connect the entire journey of a threat indicator—from ingestion to classification, scoring, review, and controlled sharing.

The platform supports several ways of bringing intelligence into the system, including RSS feeds, text or paste-based submissions, and CSV uploads containing indicators of compromise. These inputs are normalized into a common structure so that different kinds of information can be handled through the same workflow.

I also wanted the platform to do more than store raw indicators. The machine-learning pipeline uses a TF-IDF and Logistic Regression classifier to categorize threat intelligence into types such as malware, phishing, vulnerabilities, leaks, discussions, and benign information. It also produces severity and credibility scores to help analysts prioritize what deserves attention.

### The Decisions Behind the Project

One of my biggest decisions was to make North Star a multi-organization platform. Threat intelligence becomes more useful when it can be shared, but sharing everything without restrictions would create its own problems.

I designed the federation workflow around policy thresholds, contributor reputation, and source visibility. Organizations can share intelligence with one another while retaining control over what becomes visible. This made the project more interesting than simply collecting data into a central feed.

Another important decision was to include an integrity layer. Threat intelligence is only useful if people can trust that the information has not been silently altered. North Star uses an append-only, hash-chained ledger to make changes detectable and provide a way to verify the integrity of stored records.

I also explored semantic similarity using pgvector, allowing related intelligence records to be compared rather than relying only on exact matches. This was particularly interesting to me because it connects traditional data processing with the possibilities of AI-assisted analysis.

The interface was designed around analyst workflows: filtering a feed, opening an intelligence record, reviewing its classification and evidence, checking contributor information, and examining its integrity proof.

### How I Approached the Technology

I used a stack that allowed me to work across the frontend, backend, data layer, and machine-learning components.

- **Frontend:** Next.js 14 and Tailwind CSS
- **Backend:** FastAPI
- **Database:** PostgreSQL with pgvector
- **Background processing:** Redis and Celery
- **Machine learning:** scikit-learn, TF-IDF, and Logistic Regression
- **Infrastructure:** Docker Compose

I also explored an optional larger language-model classification path using vLLM and Qwen. This gave the project room to experiment with more advanced AI workflows while retaining a lighter baseline classifier.

Working across these components helped me understand how the pieces of an AI product depend on one another. A model alone does not make a useful product. The surrounding data pipeline, API, permissions, storage, interface, and reliability mechanisms matter just as much.

### What Came of It

North Star developed into a working local-first hackathon prototype with a full-stack architecture and several connected workflows.

The project includes threat ingestion, classification, severity and credibility scoring, organization-level access control, contributor reputation, federation, similarity search, and integrity verification. It also includes a demo flow that makes it possible to explore the system from the intelligence feed through to the audit process.

For me, the biggest outcome was getting to explore cybersecurity and AI as one connected engineering problem. I moved beyond thinking about threat intelligence as a collection of reports and started thinking about how a platform could help organize, evaluate, and share it.

The project also gave me a better appreciation for the engineering that sits behind trust. Authentication, permissions, provenance, deduplication, and auditability are not just extra features in a security product. They are part of what makes the product credible.

### What I Learned

North Star reminded me that building ambitious technical projects is often about connecting many smaller systems and making their behavior understandable.

I learned to think more carefully about how data enters a system, how it is transformed, who is allowed to access it, and how its integrity can be checked later. I also became more interested in the difference between adding AI for the sake of novelty and using it where it can genuinely help people work with information.

There is still room to improve the platform, especially around validating classification quality against real-world data, handling unreliable external feeds, and making the system easier to deploy and operate beyond a local demonstration.

But that is part of why I enjoyed building it. North Star was not just a hackathon submission for me. It was a chance to explore a field I have been curious about for years and build something that combines the parts of technology I find most exciting.

### Project Links

- **Portfolio:** https://luno-dev.netlify.app/projects/north-star
- **GitHub:** https://github.com/luno141/NORTH-STAR

---

## About Me

I’m a student developer who enjoys building things that sit at the intersection of software, AI, and systems. I’m an aspiring techie and an old nerd at heart—usually curious about how something works, why it works, and whether I can build my own version of it.

I enjoy exploring ideas through hands-on projects, from full-stack applications and AI-assisted systems to cybersecurity and low-level programming. I’m always looking for opportunities to learn, experiment, and turn interesting problems into working software.

## Contact

I’m interested in product engineering internships, AI and full-stack development opportunities, and collaborations involving technically ambitious ideas.

If you’re building something interesting, I’d like to hear about it.

**Email:** deyvikrantofficial@gmail.com

---

## AI Writing: Before and After

### Generic AI Line

“I developed an innovative AI-powered cybersecurity platform that leverages advanced machine learning to revolutionize threat detection and provide actionable insights.”

### My Edited Version

“I built North Star because I have always been curious about cybersecurity and how AI can help make sense of online threats. It started as a hackathon project, but I wanted to turn it into something more useful: a platform where threat intelligence could be collected, understood, and shared with other builders.”
# MediMind — Turning Patient Conversations into Useful Context

**Project type:** Healthcare AI  
**Role:** Product architect, full-stack developer, AI integration  
**Status:** Portfolio prototype / concept

## The problem

Healthcare starts with conversations. A patient describes what they are feeling, when it started, what makes it worse, and what they have already tried. That information can be difficult to organize, especially when the conversation is rushed or the details come in an unstructured way.

I wanted to explore how AI could help turn that raw input into something more organized and useful. I wasn't interested in building another chatbot that simply answers medical questions. I wanted to think about the workflow around the conversation itself.

## What I built

MediMind is my exploration of an AI-assisted clinical intake and decision-support workflow.

The idea is to let a user provide information through a guided intake experience, then transform that input into structured context that can support preliminary assessment and further review.

The product direction includes:

- Guided patient intake and information capture
- AI-assisted summarization and structuring of patient input
- Organized results rather than a wall of chatbot text
- A full-stack application flow that could support future healthcare workflows

The focus is on making information easier to understand and work with, not replacing a clinician or presenting an AI response as a diagnosis.

## How I approached it

I approached MediMind as a product workflow rather than a standalone model experiment.

The frontend is described in my portfolio as a Next.js and TypeScript experience. The backend direction uses Node.js and TypeScript to handle application logic and coordinate the AI-assisted workflow.

One of the main design questions was how to make the output feel structured and reviewable. Healthcare is a domain where an answer needs context. A useful system should make it possible to inspect, edit, and question the information it produces.

## What I learned

MediMind pushed me to think about AI in a more practical way. The interesting part isn't only generating text; it's deciding where that text belongs in a real user journey.

It also made me think more carefully about trust. In a healthcare-oriented product, clarity, review, and appropriate boundaries are part of the design—not features to add at the end.

## What I would improve next

- Improve the consistency of structured intake output
- Add clearer review and editing steps
- Expand guided intake scenarios
- Add stronger safeguards and escalation paths
- Validate the workflow with qualified healthcare professionals before making clinical claims

**Project repository:** https://github.com/luno141/MEDIMIND

---

# Bet0verse — Prediction Markets Inside Telegram

**Project type:** Telegram x Web3  
**Role:** Product builder, backend developer, bot workflow design  
**Status:** Hackathon prototype

## The problem

I wanted to experiment with a product that combines a familiar interface with blockchain-oriented functionality.

Telegram is already a place where people interact with bots, communities, and automated services. I thought it would be interesting to build a stateful product inside that environment instead of creating another standalone web dashboard.

That idea became Bet0verse: a Telegram bot concept for creating and participating in prediction markets, with a backend and a path toward Monad testnet integration.

## What I built

Bet0verse includes a Telegram bot built with Node.js and Telegraf. Its command-based workflow covers:

- Registering a user
- Linking a wallet address
- Creating a prediction market
- Listing open markets
- Placing a YES or NO prediction
- Resolving a market
- Viewing a balance
- Initiating a withdrawal flow

The project uses PostgreSQL with Prisma to store users, markets, bets, and transaction records.

I also created a Solidity `Betting` contract with deposit, balance, and payout functions, and configured the project around the Monad testnet.

## How I approached it

I treated Telegram as the interface layer, not the entire application.

The bot handles incoming commands, while Prisma and PostgreSQL manage persistent user and market state. The smart-contract side gave me a way to explore how a familiar chat workflow might eventually connect to blockchain transactions.

This project made me think about the gap between a product flow and the infrastructure that supports it. A command such as `/placebet` looks simple from the user's perspective, but behind it are validation, user state, market state, and transaction handling.

## What I learned

Bet0verse helped me understand how quickly a bot becomes a backend project once it needs to remember users and manage state.

It also gave me hands-on exposure to the Web3 development stack: Solidity, Hardhat, ethers.js, wallet addresses, contract interfaces, and testnet configuration.

The repository is a prototype. Some payout and withdrawal paths currently create mock transaction records rather than completing verified on-chain settlement. The contract address in the configuration is also a placeholder. I would not describe the current version as a production-ready or fully integrated on-chain market.

## What I would improve next

- Connect the bot's market lifecycle to verified contract transactions
- Replace mock payout and withdrawal records with real transaction handling
- Add access controls and safer market-resolution logic
- Improve error handling and transaction status updates
- Add tests for contract behavior and backend state consistency

**Project repository:** https://github.com/luno141/Bet0verse

---

# NeuroAssist — Exploring More Thoughtful Conversational AI

**Project type:** AI assistant  
**Role:** Concept builder, full-stack developer, conversational UX exploration  
**Status:** Concept / in progress

## The problem

Conversational AI is easy to demonstrate: send a message, receive a response, and show it in a chat window.

But building something that feels useful over time is a different challenge. A support-oriented assistant needs more than a clever response. It needs continuity, a thoughtful interaction flow, and a clear understanding of what it should and should not do.

NeuroAssist was my way of exploring that problem.

## What I wanted to build

NeuroAssist is an AI-powered mental wellness assistant concept focused on supportive conversation and guided interactions.

I wanted to explore how a full-stack application could make conversational support feel more organized than a basic prompt-and-response interface.

The product direction includes:

- A conversational interface
- Guided support and reflection flows
- Session context and continuity
- A backend layer for AI interaction
- Storage that could support user sessions and conversation history

The goal is to explore supportive interaction—not to claim that an AI assistant can diagnose or treat mental health conditions.

## How I approached it

My portfolio describes a React frontend, Flask backend, and MongoDB storage direction.

I thought about the system in three parts: the interface where a person interacts, the backend that coordinates the conversation, and the storage layer that can preserve relevant session context.

That separation helped me think beyond the chat window. A conversational product needs to manage the experience around the model, including how a session begins, how context is used, and how the user can return to an interaction.

## What I learned

NeuroAssist made me think about conversational UX as a product-design problem.

Tone matters, but so do boundaries, context, and the ability to make the experience predictable. A supportive interface should not pretend to be a professional or create the impression that every generated response is correct.

The project reflects my interest in combining AI with practical application architecture—and in building systems that feel designed for people rather than simply built around a model.

## What I would improve next

- Develop a clearer set of guided interaction flows
- Improve context handling and session management
- Add privacy-conscious controls for conversation history
- Establish clear safety boundaries and escalation guidance
- Test the experience with users and qualified professionals before making wellbeing claims

**Portfolio project page:** https://luno-dev.netlify.app/projects/neuroassist

---

# C++ Ray Tracer — Learning Graphics from the Ground Up

**Project type:** Graphics / rendering  
**Role:** Systems programmer, graphics learner  
**Status:** Portfolio project

## The problem

Most of my work sits around web development and AI, but I wanted to spend time building something closer to the machine.

Graphics programming seemed like a good excuse to learn through implementation. Instead of relying on a rendering engine to do everything, I wanted to understand how a simple image could be generated from geometry, rays, and mathematical operations.

## What I built

The C++ Ray Tracer is a minimal offline renderer that casts rays into a scene, evaluates intersections with basic geometric objects, and writes the resulting image to a PPM file.

The project focuses on the fundamentals:

- A rendering loop
- Ray and object intersection logic
- Basic geometric scene representation
- Pixel color calculation
- Image output in PPM format

It is deliberately small. The point was to understand the rendering process rather than hide it behind a large graphics framework.

## How I approached it

I approached the renderer as a sequence of small problems.

First, I needed a way to represent rays and objects. Then I needed to determine where a ray intersects an object. Finally, I needed to translate those results into pixel values and write them to an image.

That kind of work is very different from building a web interface. It forced me to think about vectors, coordinate systems, numerical behavior, and how individual calculations contribute to the final image.

## What I learned

The ray tracer gave me a reason to work with math in code instead of only reading about it.

It also reminded me why I enjoy being an old nerd about technology: sometimes the best way to understand a system is to build a small version of it yourself.

This project adds a different kind of technical work to my portfolio. It shows my interest in systems-level programming and graphics fundamentals alongside full-stack development and AI.

## What I would improve next

- Add more materials and object types
- Improve lighting and shading
- Add reflections and more advanced surface behavior
- Improve camera controls and scene composition
- Experiment with rendering quality and performance

**Project repository:** https://github.com/luno141/raytracer

---

# Portfolio Voice Card

- **Voice:** Curious, technical, direct, hands-on, and slightly playful
- **Personality:** An aspiring techie and old nerd who likes understanding how things work
- **Writing style:** Explain the problem, the decisions, and what I learned without pretending every experiment is a finished product
- **Core interests:** AI, cybersecurity, full-stack development, systems programming, and unusual technical experiments

# Short Bio

I'm Vikrant Dey, an aspiring developer who enjoys building things that sit at the intersection of software, AI, and systems thinking.

I like projects that make me dig deeper than the surface—whether that's exploring threat intelligence, experimenting with conversational AI, connecting a Telegram bot to blockchain infrastructure, or writing a tiny renderer in C++.

I'm still learning, still experimenting, and usually curious enough to take the long route if it helps me understand how something actually works.

# Contact / CTA

I enjoy working on technically interesting ideas, especially projects involving AI, cybersecurity, full-stack engineering, and systems.

If you're building something unusual, exploring an idea, or just want to talk about technology, I'd be glad to connect.

**Portfolio:** https://luno-dev.netlify.app/  
**GitHub:** https://github.com/luno141

# AI-Written Before / After

## Before

> I made some projects using AI, web development, and other technologies. I like coding and want to learn more about software development.

## After

> I build technical experiments that help me understand how software works beneath the surface. From threat-intelligence workflows and conversational AI to Telegram-based Web3 prototypes and C++ rendering, I enjoy turning curiosity into something I can run, inspect, and improve. I'm an aspiring developer with an old-nerd mindset: if a system interests me, I want to know how it works—and usually end up trying to build a version of it myself.
