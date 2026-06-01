# ChronoWisp - E8AH98O

![Build Status](https://img.shields.io/github/actions/workflow/status/your-org/chronowisp/ci.yml?branch=main&style=flat-square)
![Test Coverage](https://img.shields.io/codecov/c/github/your-org/chronowisp/main?style=flat-square)
![Ruby Version](https://img.shields.io/badge/ruby-3.2.2-brightgreen?style=flat-square)
![Rails Version](https://img.shields.io/badge/rails-7.1.3-blue?style=flat-square)
![License](https://img.shields.io/github/license/your-org/chronowisp?style=flat-square)
![Contributors](https://img.shields.io/github/contributors/your-org/chronowisp?style=flat-square)
![Deployment](https://img.shields.io/badge/deployed-on%20Heroku-purple?style=flat-square)
![Project Status](https://img.shields.io/badge/status-active-success?style=flat-square)

**"Harness the Unseen Flow of Time. Master Your Projects. Elevate Your Collaboration."**

---

## About the Project

ChronoWisp (codename: E8AH98O) is an ambitious, full-stack Ruby on Rails application designed from the ground up to revolutionize how individuals and teams manage their time, projects, and collaborative efforts. In a world increasingly demanding efficiency and seamless teamwork, ChronoWisp emerges as the essential digital assistant, weaving together sophisticated time-tracking, intuitive project management, and robust communication tools into a single, elegant platform.

The moniker "ChronoWisp" embodies our core philosophy: to provide a lightweight, yet powerful, tool that helps users perceive and control the ephemeral 'wisps' of time that often slip by unnoticed, transforming them into measurable progress and tangible achievements. The internal project code, "E8AH98O", signifies its unique identifier within our development ecosystem, representing a specific milestone and iteration in its journey to becoming a cornerstone of productivity.

Our mission is to empower users to gain crystal-clear visibility into their workflows, ensure every moment is accounted for, and foster an environment where team members can collaborate effortlessly, regardless of their location. ChronoWisp aims to eliminate the fragmentation inherent in using multiple disjointed tools for time tracking, task management, and communication, by offering a unified and harmonious experience.

Built with the developer experience in mind and focused on scalability and maintainability, ChronoWisp leverages the power and elegance of Ruby on Rails, ensuring a robust, secure, and performant backend, coupled with a responsive and engaging user interface.

**Core Vision:**
To be the most intuitive and comprehensive platform for time-aware project management, enabling individuals and teams to achieve peak productivity and collaborative synergy.

**Key Design Principles:**
*   **Intuitive Simplicity:** Complex features presented with an easy-to-understand interface.
*   **Powerful Flexibility:** Adaptable to various workflows, from agile sprints to personal to-do lists.
*   **Real-time Insights:** Instant feedback and analytics on time utilization and project progress.
*   **Seamless Collaboration:** Tools that bring teams closer, not create barriers.
*   **Scalable Performance:** Designed to grow with your team and project demands.

## Key Features

ChronoWisp is packed with features meticulously crafted to streamline your workflow and enhance productivity:

### 1. User & Team Management
*   **Secure Authentication & Authorization:** Robust user login, registration, password reset, and multi-factor authentication (MFA) support powered by Devise.
*   **Role-Based Access Control (RBAC):** Define granular permissions for users (e.g., Administrator, Project Manager, Team Member, Viewer) to control access to projects and features.
*   **Team & Organization Management:** Create organizations, invite team members, assign roles, and manage user groups within a hierarchical structure.
*   **User Profiles:** Customizable profiles with personal settings, time zone preferences, and activity logs.

### 2. Project Management
*   **Project Creation & Configuration:** Define project names, descriptions, start/end dates, budgets, and assign lead managers.
*   **Task & Subtask Management:**
    *   Create, assign, prioritize, and set due dates for tasks.
    *   Break down complex tasks into manageable subtasks for detailed tracking.
    *   Categorize tasks using tags, labels, and custom fields.
    *   Attach files (documents, images, videos) to tasks and projects.
*   **Kanban Boards:** Visualize project progress with drag-and-drop task management across customizable columns (e.g., To Do, In Progress, Review, Done).
*   **Gantt Charts (Planned):** Visualize project timelines, dependencies, and critical paths for comprehensive project planning.
*   **Milestones:** Define key project milestones and track progress towards their completion.

### 3. Time Tracking & Timesheets
*   **Manual Time Entry:** Log hours directly against tasks or projects with detailed descriptions.
*   **Automated Timer:** Start/stop a timer directly from tasks for accurate, real-time tracking.
*   **Timesheets:** Generate daily, weekly, or monthly timesheets for individual users or entire teams.
*   **Billable vs. Non-Billable Hours:** Mark time entries as billable to facilitate client invoicing.
*   **Activity Tracking (Planned):** Integrate with desktop apps to passively track application usage and suggest time entries.

### 4. Collaboration & Communication
*   **Task Comments & Discussions:** Engage in real-time discussions directly within tasks.
*   **@Mentions:** Notify specific team members in comments or task descriptions.
*   **Activity Feeds:** A centralized feed showing project updates, task changes, and team activities.
*   **File Sharing:** Securely upload and share documents, images, and other relevant files within projects or tasks using Active Storage.
*   **In-App Notifications:** Receive instant alerts for task assignments, comments, due date changes, and more.

### 5. Reporting & Analytics
*   **Customizable Dashboards:** Personalize your dashboard with widgets to display key metrics like active tasks, time spent, project progress, and upcoming deadlines.
*   **Time & Project Reports:** Generate detailed reports on time utilization, project budgets, team performance, and task completion rates.
*   **Burndown Charts:** Visualize work remaining against time, crucial for agile methodologies.
*   **Export Options:** Export reports and data in various formats (CSV, PDF) for external analysis or client sharing.

### 6. Integrations & API
*   **RESTful API:** A comprehensive API for integrating ChronoWisp with other services and custom applications.
*   **Third-Party Integrations (Planned):** Future integrations with popular tools like Slack, GitHub, Google Calendar, and more.

### 7. Customization & User Experience
*   **Dark Mode / Light Mode:** Choose your preferred visual theme.
*   **Internationalization (i18n):** Support for multiple languages, making ChronoWisp globally accessible.
*   **Responsive Design:** Optimized for seamless usage across desktops, tablets, and mobile devices.
*   **Search & Filtering:** Powerful search capabilities and advanced filters to quickly find tasks, projects, and team members.

## Technologies Used

ChronoWisp is built on a modern, robust, and scalable technology stack:

*   **Backend:**
    *   **Ruby on Rails 7.1.3:** The core framework, providing MVC architecture, RESTful routing, and ActiveRecord ORM.
    *   **Ruby 3.2.2:** The language driving the backend logic.
    *   **PostgreSQL:** The primary relational database for robust data storage and retrieval.
    *   **Redis:** Used for caching, background job queues, and Action Cable (WebSockets).
    *   **Sidekiq:** For efficient processing of background jobs (e.g., sending notifications, generating reports, email processing).
    *   **Devise:** For user authentication and authorization.
    *   **Pundit:** For granular authorization policies.
    *   **Active Storage:** For handling file uploads and attachments.
    *   **Action Cable:** For real-time features like notifications and live activity feeds.

*   **Frontend:**
    *   **Hotwire (Stimulus & Turbo):** A modern approach to building fast, rich client-side applications with minimal JavaScript.
    *   **Tailwind CSS:** A utility-first CSS framework for rapidly building custom designs.
    *   **Vite:** A fast, opinionated frontend build tool for asset compilation and development.

*   **Testing:**
    *   **RSpec:** The primary testing framework for unit, integration, and feature tests.
    *   **Capybara:** For full-stack, browser-based feature testing.
    *   **FactoryBot:** For creating test data factories.

*   **Deployment & Infrastructure:**
    *   **Git:** Version control system.
    *   **Docker:** Containerization for consistent development and deployment environments (optional, but recommended).
    *   **Heroku (Example):** A cloud platform for deploying Ruby on Rails applications. Can be deployed to AWS, Google Cloud, DigitalOcean, etc.

## Getting Started

Follow these instructions to set up and run ChronoWisp on your local machine for development and testing purposes.

### Prerequisites

Before you begin, ensure you have the following installed:

*   **Ruby:** Version `3.2.2` (use `rbenv` or `rvm` for easy management).
*   **Ruby on Rails:** Version `7.1.3`.
*   **PostgreSQL:** Database server.
*   **Node.js:** Version `18.x` or later (required for `yarn`/`npm`).
*   **Yarn:** Package manager for JavaScript (`npm install -g yarn`).
*   **Redis:** Key-value store (often used for caching and background jobs).
*   **Git:** Version control.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-org/chronowisp.git
    cd chronowisp
    ```

2.  **Install Ruby dependencies:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript dependencies:**
    ```bash
    yarn install
    ```

4.  **Set up environment variables:**
    ChronoWisp uses environment variables for sensitive data and configuration. Create a `.env.development` file in the root directory of the project, based on `.env.development.example`:

    ```bash
    # .env.development
    DATABASE_HOST=localhost
    DATABASE_USER=your_postgres_username
    DATABASE_PASSWORD=your_postgres_password
    RAILS_MASTER_KEY=your_master_key_from_config_credentials_yml_enc # Run `rails secret` if you need one, but better to use `EDITOR="code --wait" rails credentials:edit`
    SECRET_KEY_BASE=a_long_random_string_for_development # `rails secret` can generate one
    DEVise_SECRET_KEY=another_long_random_string # `rails secret` for Devise
    REDIS_URL=redis://localhost:6379/1
    MAILER_SENDER=no-reply@chronowisp.com
    # ... any other API keys or external service credentials
    ```
    *Note: For `RAILS_MASTER_KEY`, it's best practice to decrypt your `credentials.yml.enc` locally or generate one if you're starting fresh, e.g., `EDITOR="code --wait" rails credentials:edit` which will create a key if one doesn't exist.*

5.  **Database setup:**
    Create the database, run migrations, and seed initial data.
    ```bash
    rails db:create
    rails db:migrate
    rails db:seed
    ```
    The seed data will create an initial admin user (email: `admin@example.com`, password: `password`).

6.  **Start the local development server:**
    ```bash
    # In one terminal for the Rails server
    rails s

    # In another terminal for the Vite frontend assets
    bin/dev
    ```
    If you're using `bin/dev` as shown above, it will automatically start both the Rails server and the Vite development server.

7.  **Access the application:**
    Open your web browser and navigate to `http://localhost:3000`.

### Running Tests

To ensure everything is working correctly and before making any contributions, run the test suite:

```bash
bundle exec rspec
```

To run a specific test file:
```bash
bundle exec rspec spec/models/user_spec.rb
```

For feature tests involving Capybara, ensure your browser drivers (e.g., ChromeDriver) are correctly installed and configured.

### Running Background Jobs

ChronoWisp utilizes Sidekiq for background job processing. To start Sidekiq in development:

```bash
bundle exec sidekiq -C config/sidekiq.yml
```
You can access the Sidekiq web UI at `http://localhost:3000/sidekiq` (authentication might be required in production).

## Usage

Once ChronoWisp is up and running:

1.  **Sign In:** Navigate to `http://localhost:3000` and sign in with the seeded admin account (`admin@example.com`, password: `password`) or register a new user.
2.  **Create an Organization:** As a new user, you'll typically start by creating an organization for your team or personal use.
3.  **Invite Team Members:** From your organization's settings, invite colleagues by their email addresses and assign them appropriate roles.
4.  **Create Projects:** Start new projects, define their scope, and assign project managers.
5.  **Manage Tasks:** Within projects, break down work into tasks, set deadlines, assign them to team members, and track their progress using Kanban boards.
6.  **Track Time:** Use the integrated timer or manually log hours against tasks to get a clear picture of time utilization.
7.  **Collaborate:** Utilize comments, @mentions, and file attachments to keep communication centralized and efficient.
8.  **Monitor & Report:** Leverage dashboards and reports to gain insights into project health, team performance, and overall productivity.

Explore the various sections like "Projects," "Tasks," "Timesheets," and "Reports" to get a full grasp of ChronoWisp's capabilities.

## Contributing

We wholeheartedly welcome contributions to ChronoWisp! Whether it's reporting a bug, suggesting a new feature, or submitting code, your input is invaluable.

### How to Contribute

1.  **Fork the repository:**
    Click the "Fork" button at the top right of this repository's GitHub page.

2.  **Clone your forked repository:**
    ```bash
    git clone https://github.com/your-username/chronowisp.git
    cd chronowisp
    ```

3.  **Create a new branch:**
    Always create a dedicated branch for your feature or bug fix.
    ```bash
    git checkout -b feature/your-feature-name # for new features
    git checkout -b bugfix/issue-description # for bug fixes
    ```

4.  **Make your changes:**
    Implement your feature or fix the bug. Ensure your code adheres to the existing style and conventions.

5.  **Write tests:**
    Add or update tests to cover your changes. All tests must pass.
    ```bash
    bundle exec rspec
    ```

6.  **Run linters/formatters:**
    Ensure your code passes RuboCop checks.
    ```bash
    bundle exec rubocop -A # Auto-corrects most issues
    ```

7.  **Commit your changes:**
    Write clear, concise, and descriptive commit messages.
    ```bash
    git commit -m "feat: Add new dashboard widgets for project overview"
    ```
    (We follow Conventional Commits where possible, e.g., `feat:`, `fix:`, `docs:`, `chore:`)

8.  **Push your branch to your forked repository:**
    ```bash
    git push origin feature/your-feature-name
    ```

9.  **Create a Pull Request (PR):**
    *   Go to the original ChronoWisp repository on GitHub.
    *   You should see a prompt to create a new Pull Request from your branch.
    *   Provide a detailed description of your changes, including any relevant issue numbers.
    *   Ensure all CI/CD checks pass.

### Contribution Guidelines

*   **Code Style:** Follow the Ruby on Rails style guide and ensure RuboCop passes.
*   **Testing:** New features must have comprehensive test coverage. Bug fixes should include a test that reproduces the bug and then confirms the fix.
*   **Documentation:** Update README.md, inline code comments, and any relevant documentation for new features or significant changes.
*   **Issue Tracking:** Link your PR to an existing issue if applicable, or create one if your change addresses a new problem or feature request.
*   **Respectful Interaction:** Maintain a positive and respectful environment in all discussions.

### Code of Conduct

Please review our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) to understand the standards of behavior we expect within our community.

## Roadmap

ChronoWisp is continuously evolving. Here's a glimpse into our future plans and aspirations:

**Short-Term (Next 3-6 Months):**
*   **Advanced Reporting:** More customizable reports with interactive charts and drill-down capabilities.
*   **Gantt Chart View:** Visual timeline for project planning and dependency management.
*   **Desktop Application:** Native desktop apps for enhanced time tracking and notifications.
*   **Calendar Integration:** Sync tasks and deadlines with Google Calendar, Outlook Calendar, etc.
*   **Real-time Collaboration:** Enhanced live updates for task changes, comments, and project activity.
*   **Improved Notifications:** Configurable notification preferences, including email digest options.

**Mid-Term (Next 6-12 Months):**
*   **Mobile Applications:** Fully functional iOS and Android mobile apps.
*   **Advanced Integrations:** Out-of-the-box integrations with Slack, GitHub, Jira, Trello.
*   **Custom Fields & Workflows:** Ability to define custom fields for tasks and projects, and create custom approval workflows.
*   **Budget & Expense Tracking:** Module for tracking project budgets, expenses, and profitability.
*   **Client Management:** Dedicated section for managing clients, contracts, and invoicing.

**Long-Term (Beyond 12 Months):**
*   **AI-Powered Insights:** Suggestions for task prioritization, team workload balancing, and potential project delays.
*   **Voice Commands:** Integration with voice assistants for hands-free time tracking and task management.
*   **Marketplace for Plugins:** Allow third-party developers to extend ChronoWisp's functionality.
*   **Enterprise Features:** Single Sign-On (SSO), advanced audit logs, and more robust security options.

## Support

If you encounter any issues, have questions, or require assistance, please:

*   **Report Bugs:** Open an issue on our GitHub repository describing the problem in detail.
*   **Feature Requests:** Submit your ideas as a GitHub issue with the "feature request" label.
*   **General Inquiries:** Feel free to reach out to `support@chronowisp.com`.

We aim to respond to all inquiries within 24-48 hours.

## License

ChronoWisp is open-source software released under the [MIT License](LICENSE.md).

```
MIT License

Copyright (c) 2024 ChronoWisp Development Team

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Acknowledgements

We extend our sincere gratitude to:

*   The entire **Ruby on Rails** community for creating and maintaining such an incredible framework.
*   The developers of all the **gems and libraries** used in this project (Devise, Sidekiq, Hotwire, Tailwind CSS, PostgreSQL, Redis, RSpec, etc.). Your contributions are invaluable.
*   The **early adopters and testers** who provide crucial feedback and help us refine ChronoWisp.
*   **You**, for taking the time to explore ChronoWisp!

---

**Developed with ❤️ by the ChronoWisp Development Team**