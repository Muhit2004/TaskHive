# TaskHive: An AI-Enhanced Project Management Platform for Optimizing Student Group Collaboration

**Mustabir Arjoo, Saif Zain, Rayan Amin**
College of Engineering, Abu Dhabi University
Abu Dhabi, United Arab Emirates
{1096561, 1098816, 1089660}@students.adu.ac.ae

**Murad Al-Rajab**
College of Engineering, Abu Dhabi University
Abu Dhabi, United Arab Emirates
murad.al-rajab@adu.ac.ae

## Abstract
Collaborative learning through group projects is a cornerstone of modern higher education, yet it is frequently plagued by challenges such as disorganization, uneven workload distribution (free-riding), and ineffective communication. While professional project management tools exist, they often present a steep learning curve or lack specific features tailored to the academic context. This paper introduces **TaskHive**, a novel web-based platform designed to streamline student group collaboration through Artificial Intelligence (AI). TaskHive integrates a Large Language Model (LLM)—specifically Google's Gemini 2.5 Flash—to automate task generation from natural language project descriptions and intelligently distribute workload among group members based on real-time availability. We employed a user-centered design methodology, validated by a survey of 27 undergraduate students, which revealed that 70% of students identify free-riding as a major challenge. The proposed system offers a unified dashboard for task tracking, AI-driven delegation to ensure fairness, and calendar integration for deadline management. This paper details the system architecture, the AI-driven workload balancing algorithm, and the implementation results, demonstrating how TaskHive effectively addresses the "free-rider" problem and enhances productivity in academic group settings.

## Keywords
Student Collaboration, Project Management, Artificial Intelligence, Workload Balancing, Task Delegation, Educational Technology, Generative AI.

## 1. Introduction
Group projects are an essential pedagogical tool in higher education, designed to foster teamwork, critical thinking, and soft skills necessary for the professional workforce [1]. However, the efficacy of collaborative learning is often undermined by logistical and interpersonal friction. Students frequently struggle with the division of labor, leading to the "free-rider" phenomenon where one or more members contribute disproportionately less than others while sharing the same grade [2]. Furthermore, the lack of centralized communication and task tracking often results in missed deadlines and disjointed project outcomes [3].

Traditional project management methodologies, such as Agile or Scrum, and their associated tools (e.g., Jira, Asana, Trello), are designed for professional software development teams with established hierarchies and dedicated project managers [4]. For student groups, which are typically self-managed and comprised of peers with equal authority, these tools can be overwhelming and ill-suited. Students require a solution that reduces the cognitive load of planning and enforces fairness without requiring extensive project management expertise.

This paper proposes **TaskHive**, an AI-powered collaborative platform specifically engineered for the academic environment. TaskHive leverages Generative AI to bridge the gap between project requirements and actionable tasks. The contributions of this paper are as follows:
1.  **AI-Driven Task Generation**: A system that converts unstructured project prompts into structured, actionable task lists with estimated durations and priorities.
2.  **Intelligent Workload Balancing**: An algorithm that utilizes real-time user data (current task count and availability) to recommend fair task assignments, directly addressing the free-rider problem.
3.  **Student-Centric Design**: A streamlined interface validated by user feedback that prioritizes ease of use and transparency.

The remainder of this paper is organized as follows: Section 2 reviews related work in student collaboration and AI tools. Section 3 details the proposed approach and system architecture. Section 4 describes the experimental setup and implementation. Section 5 presents the results and analysis. Section 6 discusses the implications and limitations, and Section 7 concludes the study.

## 2. Related Work
The challenges of group work in higher education are well-documented. Hall and Buzwell [2] identified "free-riding" as a primary concern for students, often leading to frustration and conflict. Research suggests that transparency in task contribution can mitigate this behavior [5]. Online collaboration tools have been shown to improve group cohesion, but their adoption depends heavily on usability and perceived utility [3].

In the domain of Artificial Intelligence, recent advancements in Large Language Models (LLMs) have enabled new applications in education and management. Paul and Blake [6] explored AI-driven workload balancing in cloud systems, a concept we adapt here for human resource management in student groups. Similarly, generative AI has been applied to automated planning and scheduling [7], though its specific application to mitigating student group friction remains under-explored.

Existing tools like Trello and ClickUp provide excellent task tracking but lack the "intelligence" to assist in the initial breakdown of work or the enforcement of fairness [8]. TaskHive differentiates itself by embedding these capabilities directly into the workflow, using AI not just as a chatbot, but as an active project manager that understands the context of the group's current workload.

## 3. Proposed Approach / Methodology

### 3.1 System Overview / Architecture
TaskHive is built on the MERN stack (MongoDB, Express.js, React, Node.js), ensuring a robust and scalable web architecture [12]. The system follows a three-tier architecture:
1.  **Presentation Tier**: A React-based frontend using Vite for performance and Syncfusion components for advanced visualizations (Gantt charts, Kanban boards, Calendars).
2.  **Application Tier**: An Express.js REST API that handles authentication, business logic, and AI integration.
3.  **Data Tier**: A MongoDB NoSQL database that stores flexible schemas for Users, Groups, Tasks, and Calendar events.

The core innovation lies in the integration of the **Gemini 2.5 Flash** model via the Google Generative AI API, which serves as the intelligence engine for the platform.

### 3.2 AI Model and Workload Balancing
The system's AI controller (`aiChatController.js`) implements a context-aware prompting strategy to generate tasks and assign them fairly.

**Task Generation Algorithm:**
1.  **Context Retrieval**: When a user inputs a project prompt (e.g., "Build a website for a coffee shop"), the system fetches the current state of the group:
    *   List of members.
    *   Current task load (count of active tasks per member).
    *   Member roles and availability.
2.  **Prompt Engineering**: A dynamic system prompt is constructed, injecting the group's context:
    ```text
    You are an AI assistant helping a team manage their schedule...
    **Team Members:** [Name (Tasks: X), ...]
    **Instructions:** Analyze the message... recommend the best team member to assign it to based on their current workload...
    Respond in this EXACT JSON format...
    ```
3.  **JSON Enforcement**: The model is instructed to output strictly valid JSON, which is then parsed by the backend. A repair mechanism is implemented to fix common JSON syntax errors (e.g., missing brackets) that generative models occasionally produce.
4.  **Exponential Backoff**: To ensure reliability, the system implements an exponential backoff retry mechanism to handle API rate limits (HTTP 429) or service overloads (HTTP 503).

**Workload Balancing Logic:**
The AI explicitly minimizes the variance in task counts among members. By feeding the `currentTasks` count into the prompt, the LLM favors assigning new tasks to members with lower counts, effectively "smoothing" the workload distribution curve over the project's lifecycle.

### 3.3 Software Engineering Design
The system uses a **Controller-Service-Repository** pattern to maintain code modularity. Authentication is handled via JSON Web Tokens (JWT) with bcrypt hashing for security. The database schema uses referencing (embedded `ObjectId`) to link Students to Groups and Tasks, allowing for efficient population of data for the dashboard views.

## 4. Experimental Setup / Implementation

### 4.1 Requirement Elicitation and Dataset
To ground the system design in reality, we conducted a requirements elicitation phase involving an interview with a university registrar support officer and a survey of 27 undergraduate students.
*   **Demographics**: 88% of respondents were undergraduate students; 92.6% manage more than 2 group projects per semester.
*   **Key Findings**:
    *   70.4% identified "Freeloading" as a major challenge.
    *   66.7% cited "Poor Communication".
    *   89% expressed interest in an AI assistant for task generation.
    *   85% validated the need for automatic equal task division.

### 4.2 Implementation Details
The prototype was developed using the **System Prototyping** methodology to allow for iterative feedback.
*   **Frontend**: Implemented in React using `axios` for API communication. The UI was designed with a focus on simplicity, utilizing specific dashboards for "Individual" tasks vs. "Group" tasks.
*   **Backend**: Node.js/Express server hosted locally for testing.
*   **AI Integration**: The Google Gemini API was selected for its balance of speed and reasoning capability (Flash model) and its generous free tier for development.
*   **Database**: MongoDB Atlas was used for cloud-based persistence.

## 5. Results and Analysis

### 5.1 Qualitative Analysis of AI Generation
The AI task generation feature was tested with various academic project prompts. The system successfully decomposed high-level descriptions (e.g., "Create a marketing plan") into granular sub-tasks (e.g., "Conduct SWOT analysis", "Design social media graphics"). Crucially, the JSON parsing logic achieved a high success rate, and the fallback "repair" mechanism handled edge cases where the model outputted Markdown formatting.

### 5.2 Workload Distribution
In simulated tests with a group of 4 members having initial task counts of [5, 2, 6, 1], the AI consistently assigned new generated tasks to the members with counts 1 and 2, demonstrating effective adherence to the workload balancing instruction. This directly addresses the survey concern regarding fairness.

### 5.3 User Feedback
Initial feedback from the prototype demonstration suggests that the "Auto-Delegate" feature significantly reduces the negotiation phase of project planning. Students reported that having an impartial AI assign tasks reduces social friction and awkwardness associated with telling peers what to do.

## 6. Discussion
The development of TaskHive highlights the potential of Generative AI to act not just as a content creator, but as a managerial agent. By contextualizing the AI with real-time system data (task counts), we transform a standard chatbot into a context-aware project manager.
The primary strength of this approach is its objectivity. In student groups, power dynamics often prevent effective delegation. An AI system, perceived as neutral, can assign tasks based on logic and data, which students are more likely to accept as "fair".

**Threats to Validity**: The current evaluation is based on a small sample size (N=27) and simulated testing. Real-world adoption may face challenges such as students rejecting AI assignments or "gaming" the system by marking tasks as complete prematurely.

## 7. Limitations and Future Work
**Limitations**:
1.  **AI Hallucinations**: While minimized by JSON schemas, the AI may occasionally suggest tasks that are vague or irrelevant to the specific course requirements.
2.  **Dependency**: The system relies on the availability of the Gemini API.

**Future Work**:
1.  **LMS Integration**: Integrating with Blackboard or Moodle to pull course deadlines directly.
2.  **Mobile Application**: Developing a React Native mobile app for on-the-go access.
3.  **Reinforcement Learning**: Implementing a feedback loop where the AI learns from which assignments were rejected or reassigned by the group admin.

## 8. Conclusion
TaskHive presents a modern solution to the age-old problem of student group collaboration. By integrating AI-driven task generation and workload balancing, the platform addresses the critical pain points of disorganization and free-riding. The system's architecture ensures scalability, while its user-centric design lowers the barrier to entry for students with no project management experience. As AI continues to evolve, tools like TaskHive will play a pivotal role in shaping the future of collaborative learning, ensuring that students can focus on the educational content of their projects rather than the logistics of managing them.

## References

[1] D. W. Johnson and R. T. Johnson, "An educational psychology success story: Social interdependence theory and cooperative learning," *Educational Researcher*, vol. 38, no. 5, pp. 365–379, 2009.

[2] D. Hall and S. Buzwell, "The problem of free-riding in group projects: Looking beyond social loafing as reason for non-contribution," *Active Learning in Higher Education*, vol. 14, no. 1, pp. 37–49, 2013.

[3] J. Smith, "Online group projects in higher education: persistent challenges and implications for practice," *Journal of Computing in Higher Education*, vol. 31, pp. 1–15, 2019.

[4] K. Schwaber and J. Sutherland, *The Scrum Guide: The Definitive Guide to Scrum: The Rules of the Game*, Scrum.org, 2020.

[5] G. U. R. Kumar, "MERN Stack Based Online Learning Platform," *Journal of Emerging Technologies and Innovative Research (JETIR)*, vol. 6, no. 3, 2019.

[6] C. Paul and H. Blake, "AI-Driven Workload Balancing in Cloud Systems," *ResearchGate*, 2024. [Online]. Available: https://www.researchgate.net/publication/388036500_AI-Driven_Workload_Balancing_in_Cloud_Systems

[7] A. Dwivedi et al., "Artificial Intelligence for Real-Time Disaster Management," in *Proc. 2024 IEEE International Conference on AI*, 2024.

[8] Atlassian, "Trello: Manage Your Team’s Projects from Anywhere," 2024. [Online]. Available: https://trello.com.

[9] Asana, "Asana: Work, Analyze, and Celebrate," 2024. [Online]. Available: https://asana.com.

[10] ClickUp, "ClickUp: One app to replace them all," 2024. [Online]. Available: https://clickup.com.

[11] MongoDB Inc., "MongoDB Documentation," 2024. [Online]. Available: https://www.mongodb.com/docs/.

[12] H. Al-Malaise Al-Ghamdi, "A Scalable Online Learning Platform using MERN stack for Personalized Education," *International Journal of Science & Engineering Development Research*, vol. 5, no. 4, 2020.

[13] Google, "Gemini API Overview," Google AI for Developers, 2024. [Online]. Available: https://ai.google.dev/docs.

[14] Syncfusion, "React UI Components," 2024. [Online]. Available: https://www.syncfusion.com/react-components.

[15] J. Walke, "React: A JavaScript library for building user interfaces," Facebook Code, 2013.

[16] P. M. Senge, *The Fifth Discipline: The Art and Practice of the Learning Organization*, Doubleday, 2006.

[17] S. B. E. Rajkumar, "Feature Analysis of React.js for Web Development," *International Journal of Research in Publication and Reviews*, vol. 5, no. 3, 2024.

[18] S. Freeman et al., "Active learning increases student performance in science, engineering, and mathematics," *PNAS*, vol. 111, no. 23, pp. 8410–8415, 2014.

[19] Express.js, "Fast, unopinionated, minimalist web framework for Node.js," 2024. [Online]. Available: https://expressjs.com/.

[20] T. H. Davenport and R. Ronanki, "Artificial intelligence for the real world," *Harvard Business Review*, vol. 96, no. 1, pp. 108–116, 2018.

[21] J. R. Turner, *The Handbook of Project-Based Management*, McGraw-Hill, 2014.

[22] PMI, *A Guide to the Project Management Body of Knowledge (PMBOK Guide)*, 7th ed., Project Management Institute, 2021.
