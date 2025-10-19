git config --global user.name "Your Name"
git config --global user.email "your@email.com"# Secure Java Spring Boot Development - Prompts & Instructions
# Secure Java Spring Boot Development - Prompts & Instructions

Welcome! This repository helps developers build **secure, enterprise-grade Java Spring Boot applications** using AI-powered tools like **GitHub Copilot** and **Large Language Models (LLMs)**.

Whether you're working with **MySQL, PostgreSQL, Oracle, SQL Server, or MongoDB**, these prompts and instructions will guide you to write safe, compliant, and high-quality code faster.

---

## ⚠️ IMPORTANT DISCLAIMER

**Please read this carefully before using any content from this repository:**

### General Use
- This repository provides **guidance and examples only**. It is **not a substitute** for professional security expertise, legal advice, or compliance consulting.
- All prompts, instructions, and code examples are provided **"AS IS"** without warranty of any kind, express or implied.
- The author(s) make **no guarantees** regarding the security, accuracy, completeness, or suitability of this content for your specific use case.

### AI-Generated Code
- **AI tools can make mistakes.** Always review, test, and validate any code generated using these prompts.
- AI-generated code may contain **bugs, security vulnerabilities, or logic errors**. Never deploy AI-generated code to production without thorough review and testing.
- GitHub Copilot, ChatGPT, and other LLMs are **assistive tools**, not replacements for developer judgment and expertise.
- **You are responsible** for ensuring all code meets your organization's security, compliance, and quality standards.

### Security & Compliance
- These instructions follow **general best practices**, but your specific security requirements may differ.
- **Compliance regulations** (GDPR, PCI-DSS, HIPAA, SOC2, etc.) vary by jurisdiction and industry. Consult with legal and compliance professionals for your specific obligations.
- Security is a **continuous process**. Regularly update dependencies, patch vulnerabilities, and conduct security audits.
- This repository does **not** provide legal, financial, or regulatory advice.

### Database & Infrastructure
- Database configurations and security settings depend on your **specific environment and requirements**.
- Always follow your organization's **approved architecture patterns** and infrastructure policies.
- Test all database operations in **non-production environments** before deploying to production.
- **Backup your data** before making any schema changes or migrations.

### Third-Party Tools & Dependencies
- Instructions may reference third-party tools, libraries, and services. The author(s) are **not affiliated** with and do not endorse these tools.
- Always verify the **licensing, security, and support status** of any third-party dependency before use.
- Dependencies may have vulnerabilities. Use tools like **OWASP Dependency-Check** to scan for known issues.

### Production Use
- **Do not deploy untested code to production.** Always follow proper development, testing, staging, and deployment workflows.
- Implement **proper monitoring, logging, and alerting** before going live.
- Have **rollback plans and disaster recovery procedures** in place.
- Conduct **security audits and penetration testing** before production deployment.

### Liability
- The author(s) and contributors to this repository accept **no liability** for any damages, losses, security breaches, data loss, or other issues arising from the use of this content.
- Users assume **full responsibility** for how they implement, modify, and deploy any code or guidance from this repository.
- This repository is provided for **educational and reference purposes** only.

### No Professional Relationship
- Using this repository does **not** create any professional, advisory, or consulting relationship between you and the author(s).
- For professional consulting, security audits, or custom development, please contact the author(s) separately.

### Updates & Maintenance
- This repository may not be actively maintained or updated. Information may become outdated as technologies, security standards, and best practices evolve.
- **You are responsible** for staying current with the latest security patches, framework updates, and industry standards.

### Your Responsibility
By using this repository, you acknowledge that:
- ✅ You have read and understood this disclaimer
- ✅ You will thoroughly review, test, and validate all generated code
- ✅ You will conduct proper security assessments before production use
- ✅ You accept full responsibility for your implementation
- ✅ You will comply with all applicable laws and regulations
- ✅ You will not hold the author(s) liable for any issues arising from use of this content

---

---

## 🎯 What's Inside

This repository contains:

1. **Instructions.md** - Best practices and security standards for Java Spring Boot development
2. **Prompts.md** - Ready-to-use AI prompts for generating secure code with Copilot/LLMs
3. **README.md** - You're reading it! Guide on how to use this repository

---

## 🚀 How to Use This Repository

### Step 1: Read the Instructions
Start by opening **[Instructions.md](Instructions.md)**. This file contains:
- Secure coding standards
- Database best practices
- Security controls and compliance guidelines
- Architecture and design principles

**Use these instructions as context** when you're writing code or using AI tools.

---

### Step 2: Pick a Prompt
Open **[Prompts.md](Prompts.md)** and find a prompt that matches what you want to build. For example:
- Creating a secure REST API endpoint
- Setting up database connections
- Implementing OAuth2/JWT authentication
- Configuring CI/CD security pipelines

Each prompt has **placeholders** like `[ENTITY_NAME]`, `[DATABASE_TYPE]`, `[ROLE_LIST]` that you can customize for your project.

---

### Step 3: Use with GitHub Copilot

#### Option A: Direct Code Generation
1. Open your Java file in VS Code or IntelliJ
2. Copy a prompt from **Prompts.md**
3. Replace placeholders with your values (e.g., `[ENTITY_NAME]` → `User`)
4. Paste the prompt as a comment in your code
5. Let GitHub Copilot generate the code
6. Review and adjust as needed

**Example:**
// Create a secure REST controller to handle User using Spring Boot,
// implementing OAuth2 authentication with role-based access control for ADMIN and USER roles.
// Connect using PostgreSQL repository with parameterized queries.

// Copilot will generate the code here


---

#### Option B: Use Copilot Chat
1. Open GitHub Copilot Chat in your IDE
2. Copy the prompt from **Prompts.md**
3. Customize placeholders for your use case
4. Paste into Copilot Chat
5. Review the generated code before adding to your project

---

### Step 4: Apply Security Standards
After generating code:
- ✅ Verify it follows security best practices from **Instructions.md**
- ✅ Test thoroughly (unit tests, integration tests)
- ✅ Run security scans (SAST/DAST tools)
- ✅ Review for compliance (GDPR, PCI-DSS, HIPAA as applicable)

---

## 🛡️ Using Custom Copilot Chat Agents (Recommended for Teams)

If you want to use these prompts and instructions **without directly modifying your codebase**, you can create a **Custom GitHub Copilot Chat Agent**.

### What is a Custom Copilot Chat Agent?
A Custom Chat Agent is a specialized AI assistant that uses your instructions and prompts as **built-in context**. It helps your team generate code that automatically follows your security standards.

### How to Set It Up

#### Step 1: Create a Copilot Extension
1. Go to [GitHub Copilot Extensions](https://docs.github.com/en/copilot/building-copilot-extensions)
2. Create a new extension for your organization or team

#### Step 2: Add Instructions as Context
1. Upload **Instructions.md** as the base knowledge for your agent
2. Configure the agent to reference these security standards in every response

#### Step 3: Configure Prompt Templates
1. Import prompts from **Prompts.md** as reusable templates
2. Set up placeholder variables that team members can fill in
3. Create shortcuts like `/secure-endpoint`, `/auth-setup`, `/db-config`

#### Step 4: Share with Your Team
1. Deploy the custom agent to your organization
2. Team members can now chat with the agent directly
3. The agent will generate code following your security standards automatically

### Benefits of Custom Agents
- ✅ **No code modification needed** - Keep your source code clean
- ✅ **Consistent standards** - Every team member gets the same guidance
- ✅ **Faster onboarding** - New developers follow best practices from day one
- ✅ **Compliance ready** - Security standards are baked into every suggestion

---

## 📚 Example Workflow

### Scenario: Building a User Registration API

1. **Read Instructions.md** - Understand authentication and input validation requirements
2. **Pick a prompt** from Prompts.md:
   - "Create a secure RESTful endpoint for User Registration"
3. **Customize the prompt:**
4. **Generate code** using Copilot or Copilot Chat
5. **Review and test** the generated code
6. **Run security scan** before committing

---

## 🗂️ Supported Databases

These prompts work with:
- **MySQL** - Most popular for web applications
- **PostgreSQL** - Enterprise-grade with advanced features
- **Oracle** - Large enterprise systems
- **SQL Server** - Microsoft ecosystem
- **MongoDB** - NoSQL for flexible schemas

Just replace `[DATABASE_TYPE]` in any prompt with your database!

---

## 🎓 Who Should Use This

- **Developers** building Spring Boot APIs
- **Security engineers** implementing secure SDLC
- **DevOps teams** setting up CI/CD pipelines
- **Enterprise teams** requiring compliance (GDPR, PCI-DSS, HIPAA)
- **Anyone** using GitHub Copilot for Java development

---

## ⚠️ Important Reminders

1. **Always review AI-generated code** - AI is a co-pilot, not a replacement for your expertise
2. **Test everything** - Write unit tests and integration tests
3. **Run security scans** - Use SAST/DAST tools before deploying
4. **Never commit secrets** - Use environment variables or secret managers
5. **Follow compliance requirements** - Ensure code meets regulatory standards

---

## 🤝 Contributing

Found a useful prompt or security tip? Contributions are welcome!
1. Fork this repository
2. Add your prompt or instruction
3. Submit a pull request

---

## 📞 Questions or Feedback?

- Open an issue in this repository
- Connect with me on [LinkedIn](https://linkedin.com/in/vishadkaushik)
- Check out my other projects on [GitHub](https://github.com/Vishad16Kaushik)

---

## 📄 License

This repository is open source and available for educational and commercial use.

---

**Happy Coding! 🚀 Build secure, scalable Spring Boot applications with AI assistance.**

