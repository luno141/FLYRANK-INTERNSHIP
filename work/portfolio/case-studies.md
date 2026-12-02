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
