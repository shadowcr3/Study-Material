# Engineering Learning Roadmap

> A prerequisite-driven roadmap for developing into a full-stack developer, systems engineer, purple team security engineer, and network engineer.

## 1. Overall Strategy

The roadmap follows five principles:

1. Fundamentals before specialisation.
2. Theory accompanied by implementation.
3. Systems knowledge alongside application development.
4. Security integrated into every engineering discipline.
5. Projects used to demonstrate actual understanding.

There are no mandatory age-based deadlines. Progress depends on understanding, available time, academic commitments, and practical competence.

---

## 2. Dependency Map

```mermaid
flowchart TD
    A[Programming Fundamentals] --> B[Data Structures and Algorithms]
    A --> C[Linux Fundamentals]
    A --> D[Git and Development Tools]

    B --> E[Software Engineering]
    D --> E

    C --> F[Operating Systems]
    C --> G[Networking Fundamentals]

    E --> H[Full-Stack Development]
    E --> I[Database Engineering]

    F --> J[Systems Engineering]
    G --> K[Network Engineering]

    J --> L[Systems Security]
    K --> M[Network Security]
    H --> N[Application Security]

    L --> O[Purple Team Engineering]
    M --> O
    N --> O

    I --> P[Distributed Systems]
    J --> P
    K --> P

    P --> Q[Infrastructure and Reliability]
    H --> Q

    E --> R[AI and ML Engineering]
    J --> R
```

---

## 3. Phase 1 — Foundations

**Goal:** Become comfortable with programming, development tools, and computing fundamentals.

### Study

- [ ] Python Crash Course
- [ ] The C Programming Language
- [ ] The Linux Command Line
- [ ] How Linux Works
- [ ] The Pragmatic Programmer
- [ ] Git and GitHub
- [ ] Data structures and algorithms
- [ ] Basic SQL

### Demonstrate understanding

- [ ] Write modular Python applications.
- [ ] Understand functions, pointers, structures, and memory fundamentals in C.
- [ ] Use Linux confidently.
- [ ] Understand Git workflows.
- [ ] Work with files and databases.
- [ ] Debug programs independently.

**Exit milestone:** Build and document a command-line application with persistent data storage.

---

## 4. Phase 2 — Full-Stack Engineering

**Goal:** Understand how complete software applications are designed and implemented.

### Study

- [ ] Eloquent JavaScript
- [ ] You Don't Know JS
- [ ] Clean Code
- [ ] Node.js Design Patterns
- [ ] HTML and CSS
- [ ] Backend architecture
- [ ] Database design
- [ ] API development
- [ ] Authentication and authorisation
- [ ] Software testing

### Demonstrate understanding

- [ ] Build a responsive frontend.
- [ ] Build a backend service.
- [ ] Connect an application to a database.
- [ ] Implement input validation.
- [ ] Write automated tests.
- [ ] Document architecture and API behaviour.

**Exit milestone:** Deliver a complete full-stack application with documentation and testing.

---

## 5. Phase 3 — Systems Engineering

**Goal:** Understand the operating systems and infrastructure beneath software.

### Study

- [ ] Operating Systems: Three Easy Pieces
- [ ] Low-Level Programming
- [ ] Computer architecture fundamentals
- [ ] Process management
- [ ] Memory management
- [ ] Concurrency
- [ ] File systems
- [ ] Systems performance

### Demonstrate understanding

- [ ] Explain process and thread behaviour.
- [ ] Understand virtual memory.
- [ ] Investigate resource utilisation.
- [ ] Understand system calls.
- [ ] Build small systems utilities.
- [ ] Document performance investigations.

**Exit milestone:** Develop a systems utility and explain its architecture and operating-system interactions.

---

## 6. Phase 4 — Network Engineering

**Goal:** Develop a strong understanding of network communication and architecture.

### Study

- [ ] Computer Networking: A Top-Down Approach
- [ ] High Performance Browser Networking
- [ ] TCP/IP fundamentals
- [ ] DNS
- [ ] HTTP and HTTPS
- [ ] Routing and switching concepts
- [ ] Network architecture
- [ ] Network monitoring
- [ ] Distributed communication

### Demonstrate understanding

- [ ] Explain the TCP/IP model.
- [ ] Understand TCP and UDP behaviour.
- [ ] Understand DNS resolution.
- [ ] Explain routing fundamentals.
- [ ] Build a client-server application.
- [ ] Analyse network performance.
- [ ] Document network architectures.

**Exit milestone:** Design and document a small networked application and its communication architecture.

---

## 7. Phase 5 — Purple Team Cybersecurity

**Goal:** Understand how to assess security and improve defensive capabilities.

### Study

- [ ] Security fundamentals
- [ ] Threat modelling
- [ ] Secure software development
- [ ] Penetration Testing
- [ ] Real-World Bug Hunting
- [ ] Application security
- [ ] Network security
- [ ] Security monitoring
- [ ] Log analysis
- [ ] Incident response
- [ ] Vulnerability management

### Demonstrate understanding

- [ ] Identify common vulnerability classes.
- [ ] Explain security risks and their impact.
- [ ] Develop security requirements.
- [ ] Analyse sample security logs.
- [ ] Document detection opportunities.
- [ ] Write clear remediation reports.
- [ ] Build defensive monitoring tools.
- [ ] Practise only in authorised environments.

**Exit milestone:** Create a documented security assessment and defensive improvement plan for an owned project or authorised lab.

---

## 8. Phase 6 — DevOps and Infrastructure

**Goal:** Understand deployment, reliability, and production operations.

### Study

- [ ] Docker Deep Dive
- [ ] The DevOps Handbook
- [ ] Site Reliability Engineering
- [ ] Systems Performance
- [ ] Web Scalability for Startup Engineers
- [ ] CI/CD
- [ ] Observability
- [ ] Infrastructure architecture

### Demonstrate understanding

- [ ] Containerise an application.
- [ ] Create a basic CI pipeline.
- [ ] Implement health checks.
- [ ] Add structured logging.
- [ ] Monitor application performance.
- [ ] Document deployment procedures.
- [ ] Understand reliability and recovery planning.

**Exit milestone:** Deploy a documented application with monitoring, testing, and a repeatable deployment process.

---

## 9. Phase 7 — Advanced Specialisations

These are parallel development tracks rather than one mandatory sequence.

### Artificial Intelligence

- [ ] Mathematics for ML
- [ ] Python data ecosystem
- [ ] Machine learning fundamentals
- [ ] Neural network fundamentals
- [ ] Model evaluation
- [ ] AI application architecture
- [ ] Local inference and deployment

### Embedded Systems

- [ ] Microcontroller fundamentals
- [ ] C/C++ embedded development
- [ ] Digital electronics
- [ ] Communication protocols
- [ ] Hardware-software integration

### Advanced Systems

- [ ] Distributed systems
- [ ] Advanced networking
- [ ] Performance engineering
- [ ] Reliability architecture
- [ ] Infrastructure design

---

## 10. Project Milestone Map

| Milestone | Project |
|---|---|
| P1 | Python utility suite |
| P2 | Full-stack application |
| P3 | Systems monitoring utility |
| P4 | Network analysis application |
| P5 | Defensive security monitoring platform |
| P6 | Containerised application infrastructure |
| P7 | AI-powered engineering application |
| P8 | Integrated multi-component engineering system |

Each project should have requirements, architecture, implementation notes, tests, and a final technical report.

---

## 11. Review and Advancement

Before advancing through a phase, verify:

- [ ] I understand the major concepts.
- [ ] I can explain them without relying on the book.
- [ ] I can implement the relevant fundamentals.
- [ ] I can debug common problems.
- [ ] I have completed the practical milestone.
- [ ] I have documented what I learned.

**Important:** The objective is competence, not speed. Revisit earlier phases whenever a later subject exposes a gap in understanding.
