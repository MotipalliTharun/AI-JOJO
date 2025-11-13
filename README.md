# AI Developer Agent

A self-improving AI Developer Agent built with Next.js, TypeScript, and TailwindCSS. This system learns from feedback, adapts to new tasks, and automatically improves over time.

## Features

✨ **Core Capabilities**
- Goal understanding and task execution
- Multiple tools (code generation, email drafting, summarization, etc.)
- Memory system for preferences and past actions
- Self-improvement through feedback loops
- Clean, modern UI with dark mode support

🎨 **UI/UX**
- Responsive design (mobile-first)
- Smooth animations with Framer Motion
- Premium shadows and spacing
- Accessible color choices
- Dark mode toggle

🧠 **Intelligence**
- Learns from user feedback
- Tracks success patterns
- Adapts tool selection based on history
- Records improvements over time

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build

```bash
npm run build
npm start
```

## Architecture

### Core Components

- **Agent Engine** (`lib/agent.ts`): Main task execution engine
- **Memory System** (`lib/memory.ts`): Stores preferences, tasks, and learning data
- **Tools** (`lib/tools/`): Collection of executable tools
- **UI Components** (`components/`): React components for the dashboard

### Available Tools

1. **Summarize Text**: Condenses long text into summaries
2. **Draft Email**: Creates professional email drafts
3. **Generate Code**: Writes code in various languages
4. **Generate UI Component**: Creates React components with TailwindCSS
5. **Tailor Resume**: Customizes resumes for job applications
6. **Create LinkedIn Post**: Generates engaging social media posts
7. **Debug & Fix**: Identifies and fixes code errors
8. **Plan Tasks**: Creates structured task plans
9. **Generate PDF**: Formats content for PDF generation

## Usage Examples

- "Generate a React button component with TailwindCSS"
- "Draft an email to schedule a meeting"
- "Create a task plan for building a mobile app"
- "Summarize this text into 3 bullet points"
- "Debug this TypeScript error: Cannot find module"

## Technology Stack

- **Next.js 14**: React framework
- **TypeScript**: Type safety
- **TailwindCSS**: Styling
- **Framer Motion**: Animations
- **Lucide React**: Icons

## License

MIT

## Contributing

This is a self-improving agent - it learns from every interaction. Feel free to provide feedback and suggestions!
# AI-JOJO
