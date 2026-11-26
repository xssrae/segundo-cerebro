---
type: reference
status: inativo
created: 2026-09-13
updated: 2026-09-13
tags:
  - ideia
  - aplicacao
---

# Dev Skill Manager Application

Plan for developing a comprehensive tech project management application with documentation, planning, gamification, templates, and tagging features.

## Requirements Analysis

### Core Features
1. **Project Documentation**: Document tech projects with full development process
2. **Process Tracking**: Track development and execution steps
3. **Planning Tool**: Detailed step-by-step project planning
4. **Gamification**: Motivational system when projects are completed
5. **Template System**: Pre-defined project templates
6. **Tag System**: Categorize projects by tech area (Software Engineering, Data, ML, AI, DevOps, Cybersecurity, etc.)

## Tech Stack

### Frontend
- **Framework**: React + TypeScript
- **Build Tool**: Vite
- **UI Library**: Material-UI (MUI) or shadcn/ui
- **State Management**: React Context + hooks (or Redux Toolkit if needed)
- **Routing**: React Router
- **Forms**: React Hook Form + Zod validation

### Backend
- **Framework**: Python + FastAPI
- **Database ORM**: SQLAlchemy
- **Authentication**: JWT tokens (prepared for future multi-user)
- **API Documentation**: OpenAPI/Swagger (built-in with FastAPI)

### Database
- **Type**: SQLite (for initial development)
- **Migration Tool**: Alembic
- **Future**: Easy migration to PostgreSQL for cloud deployment

### DevOps & Deployment
- **Containerization**: Docker + Docker Compose
- **Development**: Hot reload for both frontend and backend
- **Testing**: pytest (backend), Jest/Vitest (frontend)

## Architecture

### Project Structure
```
dev-skill-manager/
├── frontend/                 # React + TypeScript frontend
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/          # Page components
│   │   ├── hooks/          # Custom React hooks
│   │   ├── services/       # API client services
│   │   ├── types/          # TypeScript type definitions
│   │   └── utils/          # Utility functions
│   ├── package.json
│   └── vite.config.ts
├── backend/                 # Python + FastAPI backend
│   ├── app/
│   │   ├── api/           # API endpoints
│   │   ├── models/        # SQLAlchemy models
│   │   ├── schemas/       # Pydantic schemas
│   │   ├── services/      # Business logic
│   │   ├── core/          # Configuration, security
│   │   └── db.py          # Database connection
│   ├── alembic/           # Database migrations
│   ├── requirements.txt
│   └── main.py
├── docker-compose.yml      # Container orchestration
└── README.md
```

## Data Model

### Core Entities

#### Users (Future-ready)
```python
User:
  - id: UUID
  - username: str
  - email: str
  - created_at: datetime
  - updated_at: datetime
```

#### Projects
```python
Project:
  - id: UUID
  - title: str
  - description: text
  - status: enum (planning, in_progress, completed, archived)
  - start_date: date
  - end_date: date (nullable)
  - template_id: UUID (nullable, foreign key)
  - user_id: UUID (foreign key, future)
  - created_at: datetime
  - updated_at: datetime
```

#### Tags
```python
Tag:
  - id: UUID
  - name: str (unique)
  - category: str (Eng Software, Dados, ML, IA, DevOps, Cybersecurity, etc.)
  - color: str (hex color for UI)
  - created_at: datetime
```

#### ProjectTags (Many-to-Many)
```python
ProjectTag:
  - project_id: UUID
  - tag_id: UUID
```

#### PlanningSteps
```python
PlanningStep:
  - id: UUID
  - project_id: UUID (foreign key)
  - title: str
  - description: text
  - order: int (for sequencing)
  - status: enum (pending, in_progress, completed)
  - due_date: date (nullable)
  - completed_at: datetime (nullable)
  - created_at: datetime
  - updated_at: datetime
```

#### Documentation
```python
Documentation:
  - id: UUID
  - project_id: UUID (foreign key)
  - section: str (architecture, implementation, testing, deployment, etc.)
  - content: text (markdown)
  - order: int
  - created_at: datetime
  - updated_at: datetime
```

#### Templates
```python
Template:
  - id: UUID
  - name: str
  - description: text
  - category: str (web-app, api, data-pipeline, ml-model, etc.)
  - is_public: bool (for future template sharing)
  - created_by: UUID (user_id, future)
  - created_at: datetime
```

#### TemplateSteps
```python
TemplateStep:
  - id: UUID
  - template_id: UUID (foreign key)
  - title: str
  - description: text
  - order: int
  - created_at: datetime
```

#### Gamification
```python
UserAchievement:
  - id: UUID
  - user_id: UUID (foreign key)
  - achievement_type: enum (first_project, speed_demon, consistency_master, etc.)
  - achieved_at: datetime
  - metadata: JSON (additional data like count, days, etc.)

ProjectCompletion:
  - id: UUID
  - project_id: UUID (foreign key)
  - user_id: UUID (foreign key)
  - completed_at: datetime
  - xp_gained: int
  - level_achieved: int
  - achievement_unlocked: str (nullable)
```

## API Endpoints Design

### Authentication (Future)
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh JWT token

### Projects
- `GET /api/projects` - List all projects
- `POST /api/projects` - Create new project
- `GET /api/projects/{id}` - Get project details
- `PUT /api/projects/{id}` - Update project
- `DELETE /api/projects/{id}` - Delete project
- `PATCH /api/projects/{id}/status` - Update project status

### Planning Steps
- `GET /api/projects/{id}/steps` - Get project planning steps
- `POST /api/projects/{id}/steps` - Create planning step
- `PUT /api/steps/{id}` - Update planning step
- `DELETE /api/steps/{id}` - Delete planning step
- `PATCH /api/steps/{id}/status` - Update step status

### Documentation
- `GET /api/projects/{id}/docs` - Get project documentation
- `POST /api/projects/{id}/docs` - Create documentation section
- `PUT /api/docs/{id}` - Update documentation
- `DELETE /api/docs/{id}` - Delete documentation

### Tags
- `GET /api/tags` - List all tags
- `POST /api/tags` - Create new tag
- `GET /api/projects/{id}/tags` - Get project tags
- `POST /api/projects/{id}/tags` - Add tag to project
- `DELETE /api/projects/{id}/tags/{tag_id}` - Remove tag from project

### Templates
- `GET /api/templates` - List all templates
- `POST /api/templates` - Create new template
- `GET /api/templates/{id}` - Get template details
- `POST /api/projects/{id}/from-template/{template_id}` - Create project from template

### Gamification
- `GET /api/user/achievements` - Get user achievements
- `GET /api/user/stats` - Get user statistics
- `POST /api/projects/{id}/complete` - Complete project and trigger gamification

## User Flows & Core Features

### 1. Project Management Flow

#### Create Project
1. User clicks "New Project" button
2. Choose between:
   - Blank project
   - From template
3. Fill in project details:
   - Title
   - Description
   - Tags (select from existing or create new)
   - Start date
4. Project created with "planning" status
5. Redirect to project dashboard

#### Project Dashboard
- **Overview Section**: Project info, status, progress bar, tags
- **Planning Tab**: Manage planning steps with drag-and-drop ordering
- **Documentation Tab**: Edit markdown documentation by section
- **Activity Tab**: Timeline of changes and completions

#### Planning Workflow
1. Add planning steps with title, description, due date
2. Reorder steps via drag-and-drop
3. Update step status (pending → in_progress → completed)
4. Visual progress indicator based on completed steps
5. Automatic project status updates based on step completion

#### Documentation Workflow
1. Pre-defined sections: Architecture, Implementation, Testing, Deployment, Lessons Learned
2. Markdown editor with live preview
3. Add custom sections
4. Auto-save functionality
5. Export to PDF/Markdown (future)

### 2. Template System Flow

#### Create Template
1. Access "Templates" from main menu
2. Click "Create Template"
3. Fill template details:
   - Name
   - Description
   - Category
4. Add template steps (similar to planning steps)
5. Save as private or public (future)

#### Use Template
1. During project creation, select "From Template"
2. Browse templates by category
3. Preview template steps
4. Create project - steps are automatically copied
5. User can customize steps after creation

#### Pre-built Templates (Initial)
- **Web Application**: Frontend, Backend, Database, API, Testing, Deployment
- **API Development**: Design, Implementation, Documentation, Testing, Deployment
- **Data Pipeline**: Data Source, Processing, Storage, Analysis, Visualization
- **ML Model**: Data Collection, Preprocessing, Model Training, Evaluation, Deployment
- **DevOps Project**: Infrastructure, CI/CD, Monitoring, Security, Documentation

### 3. Tag System Flow

#### Tag Management
1. Access "Tags" from settings
2. Create new tags with:
   - Name
   - Category (Eng Software, Dados, ML, IA, DevOps, Cybersecurity)
   - Color picker for visual identification
3. Edit/delete existing tags
4. View tag usage statistics

#### Project Tagging
1. During project creation/edit, select relevant tags
2. Filter projects by tags in project list
3. See tag clouds/charts for project distribution
4. Click tag to see all related projects

### 4. Gamification System

#### XP & Leveling System
- **Base XP per project**: 100 XP
- **Bonuses**:
  - Complete within estimated time: +50 XP
  - Comprehensive documentation: +30 XP
  - Using template: +20 XP
  - Streak bonus (3+ projects in month): +100 XP
- **Levels**: Level up every 500 XP (Level 1-10, then slower progression)

#### Achievements
- **First Project**: Complete your first project
- **Speed Demon**: Complete 3 projects within estimated time
- **Documentation Master**: Complete documentation for 5 projects
- **Template User**: Use templates for 5 projects
- **Consistency King**: Complete projects for 3 consecutive months
- **Tag Explorer**: Use tags from 5 different categories
- **Planning Pro**: Create projects with 10+ planning steps

#### Completion Celebration
When project is completed:
1. Confetti animation
2. XP gained display with breakdown
3. Achievement unlock notification (if applicable)
4. Level up notification (if applicable)
5. Motivational message based on achievement type
6. Option to share accomplishment (future)

#### Statistics Dashboard
- Total projects completed
- Total XP earned
- Current level
- Achievements unlocked
- Project completion rate
- Average project duration
- Tag distribution chart
- Monthly activity heatmap

## Implementation Roadmap

### Phase 1: Foundation & MVP (Weeks 1-2)

#### Backend Setup
- [ ] Initialize FastAPI project structure
- [ ] Configure SQLAlchemy with SQLite
- [ ] Set up Alembic for database migrations
- [ ] Create base models (User, Project, Tag, ProjectTag)
- [ ] Implement basic CRUD operations for Projects
- [ ] Add CORS configuration for frontend
- [ ] Set up environment variable management
- [ ] Create initial Alembic migration

#### Frontend Setup
- [ ] Initialize React + TypeScript project with Vite
- [ ] Configure Material-UI (MUI) or shadcn/ui
- [ ] Set up React Router for navigation
- [ ] Create base layout components
- [ ] Configure API client (axios or fetch)
- [ ] Set up React Context for global state
- [ ] Create TypeScript types matching backend models

#### Core Project Management
- [ ] Implement project list page
- [ ] Create project creation form
- [ ] Build project detail view
- [ ] Add project edit functionality
- [ ] Implement project deletion
- [ ] Add basic project status management

#### Tag System (Basic)
- [ ] Create tag management API endpoints
- [ ] Build tag creation interface
- [ ] Add tag selection in project form
- [ ] Display tags in project list/detail
- [ ] Implement basic tag filtering

### Phase 2: Planning & Documentation (Weeks 3-4)

#### Planning System
- [ ] Create PlanningStep model and API
- [ ] Build planning steps CRUD operations
- [ ] Implement drag-and-drop reordering
- [ ] Add step status management
- [ ] Create visual progress indicator
- [ ] Implement automatic project status updates
- [ ] Add due date functionality

#### Documentation System
- [ ] Create Documentation model and API
- [ ] Build markdown editor component
- [ ] Implement live preview
- [ ] Add section management
- [ ] Create pre-defined sections
- [ ] Implement auto-save functionality
- [ ] Add documentation tabs to project view

#### UI Enhancements
- [ ] Improve project dashboard layout
- [ ] Add activity timeline
- [ ] Implement responsive design
- [ ] Add loading states and error handling
- [ ] Improve form validation

### Phase 3: Template System (Week 5)

#### Template Backend
- [ ] Create Template and TemplateStep models
- [ ] Implement template CRUD API
- [ ] Add template category system
- [ ] Create "project from template" endpoint
- [ ] Seed initial pre-built templates

#### Template Frontend
- [ ] Build template management interface
- [ ] Create template browser with categories
- [ ] Add template preview functionality
- [ ] Integrate template selection in project creation
- [ ] Add template customization after creation

### Phase 4: Gamification System (Week 6)

#### Gamification Backend
- [ ] Create UserAchievement and ProjectCompletion models
- [ ] Implement XP calculation logic
- [ ] Add achievement system
- [ ] Create level progression system
- [ ] Build statistics calculation endpoints
- [ ] Add project completion trigger

#### Gamification Frontend
- [ ] Create statistics dashboard
- [ ] Implement XP display in project completion
- [ ] Add achievement notification system
- [ ] Build confetti celebration animation
- [ ] Create level up notifications
- [ ] Add motivational messages
- [ ] Implement achievement gallery

### Phase 5: Polish & Enhancement (Week 7)

#### Testing
- [ ] Write backend unit tests with pytest
- [ ] Create frontend component tests with Vitest
- [ ] Add integration tests for critical flows
- [ ] Implement E2E tests with Playwright (optional)

#### Performance & UX
- [ ] Optimize API response times
- [ ] Add client-side caching
- [ ] Implement optimistic UI updates
- [ ] Add keyboard shortcuts
- [ ] Improve accessibility (ARIA labels, keyboard nav)

#### Documentation
- [ ] Write API documentation
- [ ] Create user guide
- [ ] Add deployment instructions
- [ ] Document development setup

### Phase 6: Deployment & Future Prep (Week 8)

#### Deployment
- [ ] Create Docker configuration
- [ ] Set up Docker Compose for local development
- [ ] Add production environment configuration
- [ ] Create deployment scripts
- [ ] Set up database backup strategy

#### Future-Proofing
- [ ] Add authentication scaffolding (JWT)
- [ ] Implement user association in models
- [ ] Create multi-user API structure
- [ ] Add PostgreSQL migration guide
- [ ] Implement data export functionality

## File Structure & Key Files to Create

### Backend Files
```
backend/
├── main.py                          # FastAPI app entry point
├── requirements.txt                 # Python dependencies
├── alembic.ini                      # Alembic configuration
├── app/
│   ├── __init__.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py               # Settings and environment variables
│   │   └── security.py             # JWT and password hashing (future)
│   ├── db.py                       # Database connection
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── project.py
│   │   ├── tag.py
│   │   ├── planning_step.py
│   │   ├── documentation.py
│   │   ├── template.py
│   │   └── gamification.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── project.py
│   │   ├── tag.py
│   │   ├── planning_step.py
│   │   ├── documentation.py
│   │   ├── template.py
│   │   └── gamification.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py                 # Dependencies (auth, db session)
│   │   ├── projects.py
│   │   ├── tags.py
│   │   ├── planning.py
│   │   ├── documentation.py
│   │   ├── templates.py
│   │   └── gamification.py
│   └── services/
│       ├── __init__.py
│       ├── project_service.py
│       ├── gamification_service.py
│       └── template_service.py
└── alembic/
    ├── versions/
    └── env.py
```

### Frontend Files
```
frontend/
├── package.json
├── vite.config.ts
├── tsconfig.json
├── index.html
└── src/
    ├── main.tsx                    # App entry point
    ├── App.tsx                     # Main app component
    ├── vite-env.d.ts
    ├── components/
    │   ├── common/
    │   │   ├── Layout.tsx
    │   │   ├── Header.tsx
    │   │   ├── Loading.tsx
    │   │   └── ErrorBoundary.tsx
    │   ├── projects/
    │   │   ├── ProjectList.tsx
    │   │   ├── ProjectCard.tsx
    │   │   ├── ProjectForm.tsx
    │   │   └── ProjectDetail.tsx
    │   ├── planning/
    │   │   ├── PlanningStepList.tsx
    │   │   ├── PlanningStepForm.tsx
    │   │   └── ProgressBar.tsx
    │   ├── documentation/
    │   │   ├── DocumentationEditor.tsx
    │   │   ├── MarkdownPreview.tsx
    │   │   └── SectionTabs.tsx
    │   ├── tags/
    │   │   ├── TagPicker.tsx
    │   │   ├── TagCloud.tsx
    │   │   └── TagManager.tsx
    │   ├── templates/
    │   │   ├── TemplateBrowser.tsx
    │   │   ├── TemplateCard.tsx
    │   │   └── TemplatePreview.tsx
    │   └── gamification/
    │       ├── XPDisplay.tsx
    │       ├── AchievementBadge.tsx
    │       ├── Celebration.tsx
    │       └── StatsDashboard.tsx
    ├── pages/
    │   ├── HomePage.tsx
    │   ├── ProjectsPage.tsx
    │   ├── ProjectDetailPage.tsx
    │   ├── TemplatesPage.tsx
    │   ├── TagsPage.tsx
    │   └── StatsPage.tsx
    ├── hooks/
    │   ├── useProjects.ts
    │   ├── useTags.ts
    │   ├── useTemplates.ts
    │   └── useGamification.ts
    ├── services/
    │   ├── api.ts                  # API client configuration
    │   ├── projectService.ts
    │   ├── tagService.ts
    │   ├── templateService.ts
    │   └── gamificationService.ts
    ├── types/
    │   ├── project.ts
    │   ├── tag.ts
    │   ├── template.ts
    │   └── gamification.ts
    ├── context/
    │   └── AppContext.tsx          # Global state management
    └── utils/
        ├── validation.ts
        └── formatting.ts
```

## Verification Strategy

### Testing Approach
- **Backend Tests**: pytest with coverage for all API endpoints
- **Frontend Tests**: Vitest for component testing, React Testing Library
- **Integration Tests**: Test critical user flows (create project, complete project)
- **Manual Testing**: User acceptance testing for each phase

### Build & Validation Commands
```bash
# Backend
cd backend
pytest --cov=app tests/
alembic upgrade head

# Frontend
cd frontend
npm run build
npm run test
npm run lint

# Full Stack
docker-compose up --build
docker-compose down
```

## Risks & Considerations

### Technical Risks
- **SQLite Limitations**: File-based database may have concurrency issues in future multi-user scenario
  - Mitigation: Design models to be database-agnostic, provide PostgreSQL migration path
- **State Management**: React Context may become complex as app grows
  - Mitigation: Start with Context, migrate to Redux Toolkit if needed
- **Real-time Features**: No real-time updates planned initially
  - Mitigation: Can add WebSocket support later if needed

### Scope Risks
- **Feature Creep**: Gamification system could become very complex
  - Mitigation: Start with basic XP/levels, add achievements iteratively
- **Template System**: Creating good templates requires domain knowledge
  - Mitigation: Start with basic templates, refine based on user feedback

### Timeline Considerations
- 8-week timeline is aggressive for a single developer
- Can extend by 2-3 weeks if testing reveals issues
- Phases can be adjusted based on priorities

## Summary

The Dev Skill Manager will be a full-stack web application built with React + TypeScript (frontend) and Python + FastAPI (backend), using SQLite for data storage. The application will provide:

1. **Project Management**: Create, track, and document tech projects
2. **Planning System**: Step-by-step project planning with progress tracking
3. **Documentation**: Markdown-based documentation with multiple sections
4. **Template System**: Pre-built project templates for quick starts
5. **Tag System**: Categorize projects by tech area (Software Engineering, Data, ML, AI, DevOps, Cybersecurity)
6. **Gamification**: XP system, levels, achievements, and motivational celebrations

The implementation is planned in 6 phases over 8 weeks, starting with foundation and MVP, then adding planning/documentation, templates, gamification, and finally polishing for deployment. The architecture is designed to be future-proof, allowing easy migration to multi-user support and PostgreSQL when needed.

## Next Steps After Approval

1. Initialize project structure (frontend + backend directories)
2. Set up development environment (install dependencies, configure tools)
3. Create initial database schema with Alembic migrations
4. Build basic project CRUD operations (backend + frontend)
5. Implement planning system with drag-and-drop
6. Add documentation features with markdown editor
7. Build template system with pre-built templates
8. Implement gamification (XP, levels, achievements)
9. Test thoroughly and deploy with Docker
