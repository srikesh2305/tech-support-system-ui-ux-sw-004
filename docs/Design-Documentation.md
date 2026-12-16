# Design Documentation — Tech Support System UI (UX-SW-004)

**Student:** Srikesh · **Student Code:** DAS016454 · **Task ID:** UX-SW-004 · **Domain:** Software Company / Tech Support · **Tool:** Figma
**Task Link:** https://www.freeinternships.in/ui-ux-internship/virtual-ui-ux-internship-tech-support-ux-sw-004.php
**Figma:** https://www.figma.com/design/9SjMTRYTp3ID3IhrXf5K1p

## Objective
Design a complete tech support system UI — live chat, ticket management, knowledge base, agent dashboard, customer feedback and support analytics — as a high-fidelity, interactive Figma prototype. The product is named **HelpDesk Pro**.

## Research & Planning
I studied patterns from Zendesk, Freshdesk and Intercom: chat-first entry points, status-badge ticket queues, searchable help centres, and CSAT feedback loops. Two personas guided the design: the **customer** (wants a fast, clear answer and visible progress) and the **support agent** (wants priority-sorted queues and SLA awareness). The journey mapped was: issue → search/chat → ticket → updates → resolution → feedback.

## Design System (created for this task)
- **Colors:** Primary Teal `#0F766E`, Primary Dark `#115E59`, Accent `#0891B2`, Background `#F4F7F7`, Text `#102A2E`. Ticket status colors: Open `#2563EB` (blue), Pending `#D97706` (amber), Resolved `#16A34A` (green), Urgent `#DC2626` (red).
- **Typography:** Inter for headings, Poppins for body/chat/data.
- **Spacing:** 8px grid (4/8/16/24/32); 248px sidebar, 40px content padding, 16px card radius, 24px gutters.
- **Components:** buttons, inputs, search, status/priority badges, KPI cards, chat bubbles, quick-reply chips, ticket table, timeline, rating stars.
- **States:** chat typing indicator, ticket status states, empty state, loading skeleton, error state (all shown on the Design System page).

## Screens Designed
1. **Support Home** — Start chat / create ticket options, article search, category cards, popular articles, My Tickets summary
2. **Live Chat Interface** — Agent header with online status, sent/received bubbles, attachment card, typing indicator, quick replies, composer
3. **Ticket Creation** — Subject, category, visual priority selector, platform, description with counter, drag-and-drop attachments, SLA tips
4. **Ticket Detail** — Conversation thread, status/priority badges, status timeline, assignee, reply / resolve / close actions
5. **Knowledge Base** — Large search, 6 category cards, FAQ answers
6. **Agent Dashboard** — KPIs, assigned-ticket queue table with priority/status badges, team queue load, SLA risk
7. **Feedback & Rating** — Star rating, what-went-well chips, satisfaction survey, comment, CSAT/NPS summary
8. **Support Analytics** — Ticket trend chart, category breakdown, agent performance table, insight callout

Plus: Cover page, Design System page, tablet Support Home (768px), mobile Chat (375px) and mobile Support Home (375px).

## Key Design Decisions
- **Teal primary** — calm and trustworthy for users who already have a problem; distinct from a generic blue admin theme.
- **Status color = meaning** — blue/amber/green/red are reserved for ticket state everywhere (badges, timeline, queue), so urgency is readable at a glance.
- **Three clear entry paths** on Support Home (chat, ticket, search) because customers arrive with different urgency levels.
- **Context stays visible** — chat and ticket screens keep ticket number, priority, assignee and timeline beside the conversation.
- **Quick replies + typing indicator** reduce effort and uncertainty in live chat.
- **Visual priority selector** (color chips) instead of a dropdown makes urgency a deliberate choice.
- **Feedback in layers** — stars first (fastest signal), then chips, survey and optional comment.
- **Responsive rules** — sidebar → icon rail (tablet) → bottom navigation (mobile); chat goes full-screen on mobile with thumb-friendly composer.

## Interactions / Prototype
Sidebar navigation links all 8 desktop screens; main CTAs (Start Live Chat, Create Ticket, View Ticket, Mark as Resolved, Rate Support, View Analytics, etc.) connect the customer journey end-to-end. Dissolve transition, ease-out, 0.25s. Flow starts at Support Home.

## Learning Outcomes
Designing conversational UI (bubbles, typing, quick replies), ticket-workflow design with status timelines, building an original design system with semantic status colors, agent-side queue design, feedback/CSAT patterns, responsive adaptation, and interactive prototyping in Figma.

## Submission Checklist
- [x] Cover + design system pages
- [x] 8 desktop screens (1440px) + tablet (768px) + mobile (375px)
- [x] States: typing, ticket status, empty, loading, error
- [x] Interactive prototype wiring (builder script ready; see note in report)
- [x] Screenshots (13)
- [x] Demo video 3–5 min + thumbnail
- [x] Design documentation / project report
- [ ] YouTube upload (pending)
- [ ] GitHub repository (pending)
- [ ] Blog post + task submission (pending)
