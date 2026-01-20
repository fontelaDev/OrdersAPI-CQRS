# CQRS from Scratch in .NET Web API

This project is a **hands-on implementation of the CQRS (Command Query Responsibility Segregation) pattern** using **ASP.NET Core Web API**, built **without MediatR or any external CQRS frameworks**.

The main objective is **learning and understanding CQRS at a conceptual and architectural level**, by manually designing and implementing each component involved in the pattern.

---

## 🎯 Goals

- Understand CQRS beyond libraries and abstractions
- Separate read and write responsibilities explicitly
- Implement Commands, Queries, and Handlers manually
- Apply clean and explicit application flow
- Keep the project simple and focused on learning

---

## 🧠 CQRS Overview

CQRS separates application responsibilities into two distinct models:

- **Commands**  
  - Represent write operations  
  - Modify application state  
  - Do not return data

- **Queries**  
  - Represent read operations  
  - Never modify state  
  - Return data optimized for reading

In this project, **each responsibility is handled explicitly**, without relying on MediatR or pipelines.

---

## 🏗️ Architecture

The project follows a simple and clear structure:

