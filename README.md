# SkillLink

SkillLink is a platform designed to connect students with a network of online mentors, including alumni and professionals. The goal is to provide students with easy access to guidance, feedback, and support for their academic and career development.

## 🛠️ Tech Stack

- **Languages**: TypeScript
- **Frontend**: React (Next.js)
- **Backend**: Node.js (Express or NestJS)
- **Styling**: TailwindCSS + shadcn/ui
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: JWT (JSON Web Tokens) & OAuth (Google, GitHub)
- **AI Tools**: OpenAI API, LangChain, Pinecone/Weaviate

## 🧠 AI Integration Strategy

This project leverages AI tools throughout the development lifecycle to accelerate feature creation, improve code quality, and enhance documentation.

### Code Generation

An AI-powered IDE or CLI agent (like Cursor or Copilot) will be used to scaffold new features and components efficiently.

- **Backend**: Generate basic CRUD endpoints for `/users`, `/sessions`, and `/messages`.
- **Frontend**: Create React components such as `<MentorCard />` and `<SessionBookingForm />`.
- **Database**: Draft initial Prisma models for `User`, `Session`, and `Message`.

### Testing

AI will assist in generating comprehensive test suites to ensure application reliability.

- **Unit Tests**: Use AI prompts to generate unit tests with Jest for critical backend logic, such as authentication and the session booking functions.
- **Integration Tests**: Generate integration tests with Playwright to simulate end-to-end user flows, like a student registering, finding a mentor, and booking a session.

### Documentation

AI tools will be employed to maintain high-quality documentation with minimal manual effort.

- **Docstrings & Comments**: Generate clear and concise docstrings for functions and inline comments for complex logic.
- **README Maintenance**: This README will be updated and maintained by an AI agent to reflect the project's current state.

### Context-Aware Techniques

We will feed specific project context, such as database schemas and API specifications, into AI tools to generate highly relevant and accurate code.

- **API-Aware Generation**: Generate typed API functions directly from the Prisma schema (e.g., `createSession(userId, mentorId, date)`).
- **Schema-Aware Clients**: Create API clients automatically from OpenAPI documentation for integrating with third-party messaging or video services.

#### Example Prompts:

- **Testing**:
  > "Generate a Jest test suite for the `bookSession` function, ensuring it handles cases where the user is not authenticated, the mentor is unavailable, and a successful booking occurs."

- **API-Aware Generation**:
  > "Using the following Prisma schema for `User` and `Session`, generate Express.js CRUD endpoints with input validation using Zod."