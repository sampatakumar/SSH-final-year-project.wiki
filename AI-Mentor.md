<html><head></head><body><h1><span>AI Mentor — Personalized AI Career Coach</span></h1><h2><span>1. Overview</span></h2><p><span>The </span><strong><span>Smart AI Mentor</span></strong><span> is an intelligent mentoring module within Smart Skill Hub (SSH). It helps students and developers improve their technical skills, understand career requirements, plan learning activities, and prepare for interviews.</span></p><p><span>Unlike a generic chatbot, the mentor is designed to use available information from the user's Smart Skill Hub profile and learning activities to provide more relevant guidance.</span></p><p><span>The module combines:</span></p><ul><li><p><span>AI-generated mentoring through the configured Groq API.</span></p></li><li><p><span>Context-aware recommendations based on available user data.</span></p></li><li><p><span>Conversation history stored in MongoDB.</span></p></li><li><p><span>A deterministic local fallback engine for supported mentoring requests.</span></p></li></ul><h2><span>2. Objectives</span></h2><p><span>The AI Mentor aims to:</span></p><ol start="1"><li><p><span>Provide personalized technical learning guidance.</span></p></li><li><p><span>Help users understand their skill gaps.</span></p></li><li><p><span>Recommend practical projects and learning activities.</span></p></li><li><p><span>Support coding interview preparation.</span></p></li><li><p><span>Explain system design concepts.</span></p></li><li><p><span>Help users organize career development goals.</span></p></li><li><p><span>Maintain continuity across supported mentoring conversations.</span></p></li><li><p><span>Continue providing basic guidance when the external AI service is unavailable.</span></p></li></ol><h2><span>3. Key Features</span></h2><h3><span>3.1 Context-Aware Mentoring</span></h3><p><span>The mentor can incorporate available information from the user's profile and supported platform modules.</span></p><p><span>Relevant context may include:</span></p><ul><li><p><span>Target career role.</span></p></li><li><p><span>Technical skills and proficiency levels.</span></p></li><li><p><span>Identified skill gaps.</span></p></li><li><p><span>GitHub repository information.</span></p></li><li><p><span>Coding assessment results.</span></p></li><li><p><span>Learning roadmap milestones.</span></p></li></ul><p><span>This context helps the mentor tailor its recommendations to the user's current learning stage.</span></p><p><span>The information available to the mentor depends on the data collected by the application and the current implementation.</span></p><h3><span>3.2 Technical Learning Assistance</span></h3><p><span>Users can ask questions about programming concepts, development tools, software engineering, and technical problem-solving.</span></p><p><span>Example questions:</span></p><ul><li><p><span>"Explain asynchronous JavaScript with examples."</span></p></li><li><p><span>"How should I structure a React and Node.js project?"</span></p></li><li><p><span>"Explain REST API authentication."</span></p></li><li><p><span>"Help me understand database indexing."</span></p></li><li><p><span>"How can I improve the architecture of my project?"</span></p></li></ul><p><span>The mentor can explain concepts, suggest learning steps, and recommend practical exercises.</span></p><h3><span>3.3 Skill-Gap Guidance</span></h3><p><span>The mentor can use available skill-gap information to help users prioritize areas for improvement.</span></p><p><span>A typical workflow is:</span></p><ol start="1"><li><p><span>Review the user's target career role.</span></p></li><li><p><span>Examine the available skill profile.</span></p></li><li><p><span>Identify important missing or underdeveloped skills.</span></p></li><li><p><span>Recommend suitable learning resources or practical exercises.</span></p></li><li><p><span>Suggest projects that demonstrate the relevant skills.</span></p></li><li><p><span>Reassess progress after the user completes the recommended activities.</span></p></li></ol><p><span>Recommendations should be treated as guidance rather than a definitive assessment of employability.</span></p><h3><span>3.4 Learning Roadmap Assistance</span></h3><p><span>The mentor can help users understand and follow their learning objectives.</span></p><p><span>It may assist with:</span></p><ul><li><p><span>Breaking large learning goals into smaller tasks.</span></p></li><li><p><span>Understanding roadmap milestones.</span></p></li><li><p><span>Prioritizing foundational concepts.</span></p></li><li><p><span>Suggesting practice activities.</span></p></li><li><p><span>Reviewing progress and identifying next steps.</span></p></li></ul><p><span>Recommendations depend on the roadmap information available to the application.</span></p><h3><span>3.5 Coding Interview Preparation</span></h3><p><span>The mentor supports interview-preparation workflows through relevant explanations and structured practice guidance.</span></p><p><span>Example activities include:</span></p><ul><li><p><span>Reviewing data structures and algorithms.</span></p></li><li><p><span>Practicing problem-solving approaches.</span></p></li><li><p><span>Understanding time and space complexity.</span></p></li><li><p><span>Preparing explanations for coding solutions.</span></p></li><li><p><span>Reviewing common technical interview topics.</span></p></li><li><p><span>Structuring behavioral interview responses using the STAR method.</span></p></li></ul><p><span>For the best results, users should attempt problems independently before requesting hints or complete explanations.</span></p><h3><span>3.6 System Design Guidance</span></h3><p><span>The mentor can help users learn software architecture and system design.</span></p><p><span>Topics may include:</span></p><ul><li><p><span>API design.</span></p></li><li><p><span>Database modeling.</span></p></li><li><p><span>Caching strategies.</span></p></li><li><p><span>Scalability.</span></p></li><li><p><span>Reliability and fault tolerance.</span></p></li><li><p><span>Service boundaries.</span></p></li><li><p><span>Security considerations.</span></p></li><li><p><span>Performance bottlenecks.</span></p></li></ul><p><span>Users can describe a system they want to build and ask for an architectural breakdown.</span></p><h3><span>3.7 Conversation History</span></h3><p><span>The module documents persistent conversation storage using MongoDB.</span></p><p><span>Conversation history supports continuity across supported interactions, allowing users to review earlier discussions when the corresponding feature is available.</span></p><p><span>Users should avoid including passwords, access tokens, private API keys, or unnecessary sensitive personal information in conversations.</span></p><h3><span>3.8 Quick-Start Prompts</span></h3><p><span>The module supports curated prompts to help users begin a conversation.</span></p><p><span>Documented prompt categories include:</span></p>
Prompt category | Purpose
-- | --
System Design | Learn architecture concepts and design approaches.
Coding Interview Practice | Prepare for programming interviews.
Career Transition | Plan a transition toward a target technical role.
Resume Critique | Identify potential resume improvements.

<p><span>Authentication requirements vary by endpoint as documented in the backend module.</span></p><p><strong><span>Implementation note:</span></strong><span> The root README may describe some mentor routes using different names, such as </span><code><span>/conversation</span></code><span> or </span><code><span>/suggestions</span></code><span>. Check </span><code><span>backend/src/modules/mentor/routes/mentor.routes.js</span></code><span> and the current controllers for the authoritative route definitions before integrating with the API.</span></p><h2><span>9. How to Use the AI Mentor Effectively</span></h2><h3><span>Step 1: Complete Your Profile</span></h3><p><span>Add your technical skills, projects, education, and target career role where supported.</span></p><h3><span>Step 2: Build Evidence of Your Skills</span></h3><p><span>Use coding assessments and supported GitHub integration features to develop a more informative profile.</span></p><h3><span>Step 3: Ask Specific Questions</span></h3><p><span>Include the relevant context, your current understanding, and the outcome you want.</span></p><p><span>Instead of asking:</span></p><blockquote><p><span>"Teach me programming."</span></p></blockquote><p><span>Try:</span></p><blockquote><p><span>"I understand JavaScript fundamentals and React components. Create a practical plan to improve my Node.js and Express API development skills."</span></p></blockquote><h3><span>Step 4: Apply the Recommendations</span></h3><p><span>Convert advice into practical work, such as building a feature, solving a coding problem, or improving project documentation.</span></p><h3><span>Step 5: Review Your Progress</span></h3><p><span>Return to your profile, skill analysis, or roadmap and update your progress where the relevant features are available.</span></p><h2><span>10. Example Mentoring Scenarios</span></h2><h3><span>Scenario A: Becoming a Full-Stack Developer</span></h3><p><strong><span>User goal:</span></strong><span> Develop the skills required for full-stack development.</span></p><p><strong><span>Suggested interaction:</span></strong></p><ol start="1"><li><p><span>Identify existing frontend and backend skills.</span></p></li><li><p><span>Review missing foundational concepts.</span></p></li><li><p><span>Prioritize API development, databases, authentication, testing, and deployment.</span></p></li><li><p><span>Build a project that combines the relevant technologies.</span></p></li><li><p><span>Evaluate progress using practical evidence.</span></p></li></ol><h3><span>Scenario B: Improving a GitHub Portfolio</span></h3><p><strong><span>User goal:</span></strong><span> Present development projects more effectively.</span></p><p><strong><span>Suggested interaction:</span></strong></p><ol start="1"><li><p><span>Review available repository insights.</span></p></li><li><p><span>Identify incomplete documentation or unclear project descriptions.</span></p></li><li><p><span>Improve README files and setup instructions.</span></p></li><li><p><span>Highlight meaningful technical decisions.</span></p></li><li><p><span>Update the developer portfolio with accurate project information.</span></p></li></ol><h3><span>Scenario C: Preparing for Technical Interviews</span></h3><p><strong><span>User goal:</span></strong><span> Improve coding interview performance.</span></p><p><strong><span>Suggested interaction:</span></strong></p><ol start="1"><li><p><span>Identify topics that need revision.</span></p></li><li><p><span>Practice appropriate coding problems.</span></p></li><li><p><span>Explain the solution and its complexity.</span></p></li><li><p><span>Review failed cases.</span></p></li><li><p><span>Repeat practice with increasingly challenging problems.</span></p></li></ol><h2><span>11. Security and Privacy</span></h2><p><span>The AI Mentor should be used with appropriate care.</span></p><ul><li><p><span>Protected requests must be authenticated.</span></p></li><li><p><span>User context should be scoped to the authenticated account.</span></p></li><li><p><span>Private credentials must never be included in prompts unnecessarily.</span></p></li><li><p><span>AI provider credentials must remain server-side.</span></p></li><li><p><span>Conversation history must be protected by authorization and ownership checks.</span></p></li><li><p><span>Users should verify AI-generated technical guidance.</span></p></li><li><p><span>Sensitive data should not be shared unless necessary and supported by the application's privacy arrangements.</span></p></li></ul><p><span>The actual security guarantees depend on the deployed implementation and configuration.</span></p><h2><span>12. Limitations</span></h2><p><span>The AI Mentor has several important limitations:</span></p><ul><li><p><span>AI-generated answers may contain inaccurate information.</span></p></li><li><p><span>Recommendations depend on the quality and completeness of available user data.</span></p></li><li><p><span>The local fallback supports a narrower set of intents than a general-purpose language model.</span></p></li><li><p><span>External provider outages and rate limits may affect response behavior.</span></p></li><li><p><span>Conversation history and context depend on the implemented persistence and retrieval logic.</span></p></li><li><p><span>Career recommendations cannot guarantee employment, interview success, or a specific salary.</span></p></li></ul><p><span>Users should validate important technical information through practical testing and authoritative documentation.</span></p><h2><span>13. Future Improvements</span></h2><p><span>Potential enhancements for the AI Mentor include:</span></p><ul><li><p><span>More detailed learning-personalization strategies.</span></p></li><li><p><span>Additional supported mentoring intents.</span></p></li><li><p><span>Better explanations linked to verified project evidence.</span></p></li><li><p><span>Progress-aware follow-up recommendations.</span></p></li><li><p><span>Improved visibility into whether a response came from the cloud model or local fallback.</span></p></li><li><p><span>More comprehensive testing of context isolation and conversation persistence.</span></p></li></ul><p><span>These are potential improvements, not a statement that they are already implemented.</span></p><h2><span>14. Conclusion</span></h2><p><span>The Smart AI Mentor is designed to connect a student's available skill evidence, learning goals, and career objectives with personalized technical guidance.</span></p><p><span>By combining Groq-based inference with a deterministic local fallback, the module aims to provide useful mentoring while reducing dependence on a single external AI service.</span></p><p><span>Its greatest value comes from combining guidance with action: learn a concept, practice it, build a project, review the results, and continue improving.</span></p><h2><span>15. References</span></h2><ul><li><p><a href="https://github.com/sampatakumar/SSH-final-year-project"><span>Smart Skill Hub Repository</span></a></p></li><li><p><a href="https://github.com/sampatakumar/SSH-final-year-project/blob/main/backend/README.md"><span>Backend README</span></a></p></li><li><p><a href="https://github.com/sampatakumar/SSH-final-year-project/blob/main/backend/src/modules/mentor/README.md"><span>AI Mentor Module README</span></a></p></li><li><p><a href="https://console.groq.com/docs"><span>Groq Documentation</span></a></p></li><li><p><a href="https://firebase.google.com/docs"><span>Firebase Documentation</span></a></p></li><li><p><a href="https://www.mongodb.com/docs/"><span>MongoDB Documentation</span></a></p></li></ul></body></html># AI Mentor — Personalized AI Career Coach

## 1. Overview

The **Smart AI Mentor** is an intelligent mentoring module within Smart Skill Hub (SSH). It helps students and developers improve their technical skills, understand career requirements, plan learning activities, and prepare for interviews.

Unlike a generic chatbot, the mentor is designed to use available information from the user's Smart Skill Hub profile and learning activities to provide more relevant guidance.

The module combines:
- AI-generated mentoring through the configured Groq API.
- Context-aware recommendations based on available user data.
- Conversation history stored in MongoDB.
- A deterministic local fallback engine for supported mentoring requests.

## 2. Objectives

The AI Mentor aims to:

1. Provide personalized technical learning guidance.
2. Help users understand their skill gaps.
3. Recommend practical projects and learning activities.
4. Support coding interview preparation.
5. Explain system design concepts.
6. Help users organize career development goals.
7. Maintain continuity across supported mentoring conversations.
8. Continue providing basic guidance when the external AI service is unavailable.

## 3. Key Features

### 3.1 Context-Aware Mentoring

The mentor can incorporate available information from the user's profile and supported platform modules.

Relevant context may include:
- Target career role.
- Technical skills and proficiency levels.
- Identified skill gaps.
- GitHub repository information.
- Coding assessment results.
- Learning roadmap milestones.

This context helps the mentor tailor its recommendations to the user's current learning stage.

The information available to the mentor depends on the data collected by the application and the current implementation.

### 3.2 Technical Learning Assistance

Users can ask questions about programming concepts, development tools, software engineering, and technical problem-solving.

Example questions:
- "Explain asynchronous JavaScript with examples."
- "How should I structure a React and Node.js project?"
- "Explain REST API authentication."
- "Help me understand database indexing."
- "How can I improve the architecture of my project?"

The mentor can explain concepts, suggest learning steps, and recommend practical exercises.

### 3.3 Skill-Gap Guidance

The mentor can use available skill-gap information to help users prioritize areas for improvement.

A typical workflow is:

1. Review the user's target career role.
2. Examine the available skill profile.
3. Identify important missing or underdeveloped skills.
4. Recommend suitable learning resources or practical exercises.
5. Suggest projects that demonstrate the relevant skills.
6. Reassess progress after the user completes the recommended activities.

Recommendations should be treated as guidance rather than a definitive assessment of employability.

### 3.4 Learning Roadmap Assistance

The mentor can help users understand and follow their learning objectives.

It may assist with:
- Breaking large learning goals into smaller tasks.
- Understanding roadmap milestones.
- Prioritizing foundational concepts.
- Suggesting practice activities.
- Reviewing progress and identifying next steps.

Recommendations depend on the roadmap information available to the application.

### 3.5 Coding Interview Preparation

The mentor supports interview-preparation workflows through relevant explanations and structured practice guidance.

Example activities include:
- Reviewing data structures and algorithms.
- Practicing problem-solving approaches.
- Understanding time and space complexity.
- Preparing explanations for coding solutions.
- Reviewing common technical interview topics.
- Structuring behavioral interview responses using the STAR method.

For the best results, users should attempt problems independently before requesting hints or complete explanations.

### 3.6 System Design Guidance

The mentor can help users learn software architecture and system design.

Topics may include:
- API design.
- Database modeling.
- Caching strategies.
- Scalability.
- Reliability and fault tolerance.
- Service boundaries.
- Security considerations.
- Performance bottlenecks.

Users can describe a system they want to build and ask for an architectural breakdown.

### 3.7 Conversation History

The module documents persistent conversation storage using MongoDB.

Conversation history supports continuity across supported interactions, allowing users to review earlier discussions when the corresponding feature is available.

Users should avoid including passwords, access tokens, private API keys, or unnecessary sensitive personal information in conversations.

### 3.8 Quick-Start Prompts

The module supports curated prompts to help users begin a conversation.

Documented prompt categories include:

| Prompt category | Purpose |
|---|---|
| System Design | Learn architecture concepts and design approaches. |
| Coding Interview Practice | Prepare for programming interviews. |
| Career Transition | Plan a transition toward a target technical role. |
| Resume Critique | Identify potential resume improvements. |

The exact prompt text and available categories depend on the current implementation.

## 4. AI Mentor Architecture

The Smart Mentor module uses a hybrid architecture that combines a cloud-based language model with a local rule-based fallback.

### High-Level Workflow

```text
+---------------------------+
|       User Message        |
+-------------+-------------+
              |
              v
+---------------------------+
| Authentication & Request  |
|       Validation          |
+-------------+-------------+
              |
              v
+---------------------------+
| Build Available User      |
| Context                   |
|                           |
| - Skills and skill gaps   |
| - Target role             |
| - GitHub activity         |
| - Roadmap progress        |
+-------------+-------------+
              |
              v
+---------------------------+
| Attempt Groq AI Request   |
+-------------+-------------+
              |
       +------+------+
       |             |
       v             v
+-------------+ +------------------+
| Groq Success | | API Unavailable  |
|              | | or Rate Limited  |
+------+------+ +--------+---------+
       |                 |
       v                 v
+-------------+ +------------------+
| AI-Generated| | Local Rule-Based |
| Response    | | Fallback         |
+------+------+ +--------+---------+
       |                 |
       +--------+--------+
                |
                v
+---------------------------+
| Save Conversation Turn    |
| Where Supported           |
+-------------+-------------+
              |
              v
+---------------------------+
| Return Mentor Response    |
+---------------------------+
```

This diagram represents the documented design. Exact execution paths and error handling should be confirmed against the current source code.

## 5. AI Technology

### Groq API

The module uses the Groq API for language-model inference.

The backend module documentation identifies these example models:

- `llama-3.3-70b-versatile`
- `llama-3.1-8b-instant`

Model availability and configuration may change. The active model depends on the backend configuration and provider availability.

The AI service can generate natural-language explanations, structured recommendations, and contextual mentoring responses.

### Local Fallback Engine

When the Groq API key is unavailable, a request times out, or a rate limit is encountered, the documented design can switch to a deterministic local rule-based NLP engine for supported intents.

This fallback is intended to maintain basic mentoring functionality without depending entirely on an external AI provider.

**Important:** Local fallback responses are rule-based. They should not be assumed to provide the same breadth of reasoning as a cloud-based language model.

## 6. Local Fallback Categories

The backend module documentation identifies several intent categories.

| Category | Purpose |
|---|---|
| `skill_gap` | Uses available skill-gap information to suggest priorities and practical projects. |
| `roadmap_progress` | Helps interpret roadmap progress and organize milestones. |
| `system_design` | Provides architecture-oriented guidance and design checklists. |
| `interview_prep` | Provides structured interview preparation guidance. |

The fallback engine uses intent matching and response templates to produce relevant advice for supported categories.

Its behavior depends on the implemented rules and the user context available at runtime.

## 7. Mentoring Request Lifecycle

A typical mentoring request follows these stages.

### Stage 1: User Input

The user submits a question or mentoring request through the frontend.

### Stage 2: Authentication

The backend verifies the user's authentication credentials for protected operations.

### Stage 3: Context Assembly

The application gathers relevant information available to the mentor, such as skill gaps, career goals, repository information, and roadmap progress.

### Stage 4: AI Processing

The backend attempts to obtain a response from the configured Groq model.

### Stage 5: Fallback Handling

If the cloud request cannot be completed, the application may use the local fallback engine for supported requests.

### Stage 6: Conversation Persistence

The documented module stores conversation messages in MongoDB.

### Stage 7: Response Delivery

The backend returns the mentor response to the frontend for display.

The exact request and response formats are defined by the current API implementation.

## 8. API Endpoints

The backend module README documents the following mentor endpoints.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/mentor/chat` | Submits a message and returns a mentor response. |
| GET | `/api/v1/mentor/history` | Retrieves conversation history. |
| DELETE | `/api/v1/mentor/history` | Clears conversation history. |
| GET | `/api/v1/mentor/prompts` | Retrieves curated mentoring prompts. |
| GET | `/api/v1/mentor/context` | Retrieves available mentor context. |

Authentication requirements vary by endpoint as documented in the backend module.

**Implementation note:** The root README may describe some mentor routes using different names, such as `/conversation` or `/suggestions`. Check `backend/src/modules/mentor/routes/mentor.routes.js` and the current controllers for the authoritative route definitions before integrating with the API.

## 9. How to Use the AI Mentor Effectively

### Step 1: Complete Your Profile

Add your technical skills, projects, education, and target career role where supported.

### Step 2: Build Evidence of Your Skills

Use coding assessments and supported GitHub integration features to develop a more informative profile.

### Step 3: Ask Specific Questions

Include the relevant context, your current understanding, and the outcome you want.

Instead of asking:

> "Teach me programming."

Try:

> "I understand JavaScript fundamentals and React components. Create a practical plan to improve my Node.js and Express API development skills."

### Step 4: Apply the Recommendations

Convert advice into practical work, such as building a feature, solving a coding problem, or improving project documentation.

### Step 5: Review Your Progress

Return to your profile, skill analysis, or roadmap and update your progress where the relevant features are available.

## 10. Example Mentoring Scenarios

### Scenario A: Becoming a Full-Stack Developer

**User goal:** Develop the skills required for full-stack development.

**Suggested interaction:**

1. Identify existing frontend and backend skills.
2. Review missing foundational concepts.
3. Prioritize API development, databases, authentication, testing, and deployment.
4. Build a project that combines the relevant technologies.
5. Evaluate progress using practical evidence.

### Scenario B: Improving a GitHub Portfolio

**User goal:** Present development projects more effectively.

**Suggested interaction:**

1. Review available repository insights.
2. Identify incomplete documentation or unclear project descriptions.
3. Improve README files and setup instructions.
4. Highlight meaningful technical decisions.
5. Update the developer portfolio with accurate project information.

### Scenario C: Preparing for Technical Interviews

**User goal:** Improve coding interview performance.

**Suggested interaction:**

1. Identify topics that need revision.
2. Practice appropriate coding problems.
3. Explain the solution and its complexity.
4. Review failed cases.
5. Repeat practice with increasingly challenging problems.

## 11. Security and Privacy

The AI Mentor should be used with appropriate care.

- Protected requests must be authenticated.
- User context should be scoped to the authenticated account.
- Private credentials must never be included in prompts unnecessarily.
- AI provider credentials must remain server-side.
- Conversation history must be protected by authorization and ownership checks.
- Users should verify AI-generated technical guidance.
- Sensitive data should not be shared unless necessary and supported by the application's privacy arrangements.

The actual security guarantees depend on the deployed implementation and configuration.

## 12. Limitations

The AI Mentor has several important limitations:

- AI-generated answers may contain inaccurate information.
- Recommendations depend on the quality and completeness of available user data.
- The local fallback supports a narrower set of intents than a general-purpose language model.
- External provider outages and rate limits may affect response behavior.
- Conversation history and context depend on the implemented persistence and retrieval logic.
- Career recommendations cannot guarantee employment, interview success, or a specific salary.

Users should validate important technical information through practical testing and authoritative documentation.

## 13. Future Improvements

Potential enhancements for the AI Mentor include:

- More detailed learning-personalization strategies.
- Additional supported mentoring intents.
- Better explanations linked to verified project evidence.
- Progress-aware follow-up recommendations.
- Improved visibility into whether a response came from the cloud model or local fallback.
- More comprehensive testing of context isolation and conversation persistence.

These are potential improvements, not a statement that they are already implemented.

## 14. Conclusion

The Smart AI Mentor is designed to connect a student's available skill evidence, learning goals, and career objectives with personalized technical guidance.

By combining Groq-based inference with a deterministic local fallback, the module aims to provide useful mentoring while reducing dependence on a single external AI service.

Its greatest value comes from combining guidance with action: learn a concept, practice it, build a project, review the results, and continue improving.

## 15. References

- [[Smart Skill Hub Repository](https://github.com/sampatakumar/SSH-final-year-project)](https://github.com/sampatakumar/SSH-final-year-project)
- [[Backend README](https://github.com/sampatakumar/SSH-final-year-project/blob/main/backend/README.md)](https://github.com/sampatakumar/SSH-final-year-project/blob/main/backend/README.md)
- [[AI Mentor Module README](https://github.com/sampatakumar/SSH-final-year-project/blob/main/backend/src/modules/mentor/README.md)](https://github.com/sampatakumar/SSH-final-year-project/blob/main/backend/src/modules/mentor/README.md)
- [[Groq Documentation](https://console.groq.com/docs)](https://console.groq.com/docs)
- [[Firebase Documentation](https://firebase.google.com/docs)](https://firebase.google.com/docs)
- [[MongoDB Documentation](https://www.mongodb.com/docs/)](https://www.mongodb.com/docs/)