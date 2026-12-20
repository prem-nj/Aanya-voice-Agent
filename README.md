
https://github.com/user-attachments/assets/e70f3d63-9055-4f74-8445-77d4453290fc
# 🎙️ Aanya AI – AI Voice Assistant SaaS Platform

An AI-powered voice assistant SaaS platform that enables businesses to integrate intelligent, customizable voice assistants into their websites. Powered by Google's Gemini API and browser-based speech technologies, Aanya AI provides automated customer support, answers frequently asked questions, and delivers natural voice-based interactions.

\<p align="center">   \*\*Live Demo:\*\* [https://aanya-voice-agent-1.onrender.com](https://aanya-voice-agent-1.onrender.com)   \<br/>   \*\*GitHub Repository:\*\* [https://github.com/prem-nj/Aanya-voice-Agent](https://github.com/prem-nj/Aanya-voice-Agent) \</p>

---


https://github.com/user-attachments/assets/5b521c80-7920-4328-8c5b-51a3f290ef31






## 🚀 Features

### 🤖 AI-Powered Customer Support

- Intelligent responses powered by Google Gemini API.
- Automated customer support and FAQ handling.
- Context-aware responses based on business information.
- Natural conversational interactions.

### 🎤 Voice Interaction

- Speech-to-Text using Web Speech API.
- Text-to-Speech for spoken AI responses.
- Browser-based voice interaction.
- Interactive voice assistant experience.

### 🎨 Assistant Customization

- Customize assistant themes and appearance.
- Configure assistant tone and behavior.
- Add business information and FAQs.
- Configure Gemini API settings.
- Set up website navigation pages using aliases and keywords.

### 💳 SaaS Subscription Management

- Free and Pro subscription plans.
- AI usage limits based on subscription plans.
- Subscription tracking and expiry management.
- Integrated payment functionality.
- Plan-based access control.

### 🌐 Website Integration

- Embeddable AI assistant for business websites.
- Designed to help businesses automate customer interactions.
- Customizable assistant experience for different businesses.

---

## 🛠️ Technology Stack

| Technology     | Purpose                             |
| -------------- | ----------------------------------- |
| React.js       | Frontend development                |
| Node.js        | Backend runtime                     |
| Express.js     | REST API development                |
| MongoDB        | Database                            |
| Gemini API     | AI-powered responses                |
| Web Speech API | Speech recognition and voice output |
| Tailwind CSS   | Responsive UI styling               |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Website Visitor] --> B[Aanya AI Voice Assistant]
    B --> C{Input Method}
    C -->|Voice| D[Speech-to-Text]
    C -->|Text| E[User Query]
    D --> F[Backend API]
    E --> F
    F --> G[Business Context and Configuration]
    G --> H[Google Gemini API]
    H --> I[AI Generated Response]
    I --> J[Backend Response]
    J --> K[Text-to-Speech]
    K --> L[Voice Response]
    J --> M[Chat Interface]
```

---

## 💳 Subscription Plans

Aanya AI follows a subscription-based SaaS model.

| Feature                 | Free       | Pro           |
| ----------------------- | ---------- | ------------- |
| AI Assistant            | Available  | Available     |
| AI Usage                | Limited    | Higher limits |
| Assistant Customization | Plan-based | Plan-based    |
| Subscription Tracking   | Available  | Available     |
| Usage Management        | Available  | Available     |

*Actual limits and feature availability are configured within the application.*

---

## ⚙️ Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB (local or MongoDB Atlas)
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/prem-nj/Aanya-voice-Agent.git
```

### 2. Navigate to the Project

```bash
cd Aanya-voice-Agent
```

### 3. Install Dependencies

Install the frontend and backend dependencies separately.

```bash
cd Backend
npm install
```

```bash
cd ../Frontend
npm install
```

### 4. Configure Environment Variables

Create the required `.env` files in the backend and frontend directories according to the environment variables used in your application.

Example backend configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
```

Add other required credentials for authentication and payment integration according to your implementation.

**Important:** Never commit API keys, database credentials, payment secrets, or other sensitive environment variables to GitHub.

### 5. Run the Application

Start the backend:

```bash
cd Backend
npm run dev
```

Start the frontend in another terminal:

```bash
cd Frontend
npm run dev
```

Open the local frontend URL in your browser.

*Note: Use the actual scripts configured in your respective `package.json` files.*

---

## 📌 Use Cases

- **E-commerce:** Answer product and order-related FAQs.
- **Educational Institutions:** Handle admission and course-related queries.
- **Healthcare Websites:** Answer general service and appointment FAQs.
- **Business Websites:** Automate customer support.
- **Service Providers:** Provide information about services, pricing, and business details.

---

## 🔮 Future Enhancements

- Multilingual voice assistant support.
- Advanced conversation analytics.
- CRM and third-party integrations.
- Improved conversation memory.
- More subscription tiers and usage analytics.

---

## 🌐 Project Links

- **Live Application:** [https://aanya-voice-agent-1.onrender.com](https://aanya-voice-agent-1.onrender.com)
- **GitHub:** [https://github.com/prem-nj/Aanya-voice-Agent](https://github.com/prem-nj/Aanya-voice-Agent)

---

## 👨‍💻 Developer

**Prem Navnath Jadhav**

Computer Science Engineering | Full Stack Developer

- GitHub: [https://github.com/prem-nj](https://github.com/prem-nj)
- LinkedIn: [https://www.linkedin.com/in/prem-navnath-jadhav/](https://www.linkedin.com/in/prem-navnath-jadhav/)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built with React, Node.js, MongoDB and Google Gemini AI.**
