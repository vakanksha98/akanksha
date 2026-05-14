# Akanksha Verma - AI Studio Resume

<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

![React](https://img.shields.io/badge/React-19.2.1-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8.2-3178C6?logo=typescript)
![Vite](https://img.shields.io/badge/Vite-6.2.0-646CFF?logo=vite)
![License](https://img.shields.io/badge/License-MIT-green)
![Build Status](https://img.shields.io/github/actions/workflow/status/vakanksha98/akanksha/deploy.yml)

An interactive, modern resume portfolio built with React, TypeScript, and Vite. Features a responsive design with dark mode support, displaying professional experience, education, skills, and projects.

## Features

- **Responsive Design** - Optimized for desktop, tablet, and mobile views
- **Dark Mode** - Cyberpunk-inspired dark theme
- **Real-time Data** - Centralized resume data in TypeScript
- **Print-Friendly** - Clean print stylesheet for PDF export
- **Accessible** - WCAG compliant with proper ARIA labels
- **Fast Loading** - Vite-powered build with code splitting

## Tech Stack

| Category | Technology |
|----------|------------|
| Framework | React 19.2.1 |
| Language | TypeScript 5.8.2 |
| Build Tool | Vite 6.2.0 |
| Styling | Tailwind CSS |
| Icons | Lucide React |
| Deployment | Vercel / GitHub Pages |

## Quick Start

### Prerequisites

- Node.js 18+ installed
- GEMINI_API_KEY from [Google AI Studio](https://aistudio.google.com)

### Installation

```bash
# Clone the repository
git clone https://github.com/vakanksha98/akanksha.git
cd akanksha

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local
```

### Configuration

Edit `.env.local` and add your Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
```

### Development

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Project Structure

```
akanksha/
├── App.tsx              # Main app component
├── index.html           # HTML entry point
├── index.tsx            # React entry point
├── vite.config.ts       # Vite configuration
├── tsconfig.json       # TypeScript configuration
├── package.json        # Dependencies and scripts
├── data.ts            # Resume data
├── types.ts           # TypeScript interfaces
└── components/        # React components
    └── Resume/        # Resume display component
```

## Deployment

### Vercel (Recommended)

1. Push to GitHub
2. Connect repository to [Vercel](https://vercel.com)
3. Add environment variable `GEMINI_API_KEY`
4. Deploy automatically

### GitHub Pages

The repository includes GitHub Actions workflow for automatic deployment to GitHub Pages.

## Live Demo

[View Live Demo](https://ai.studio/apps/drive/1Z8ijK2JgIIAw1nTpCbo6tYJRufhxryQ3)

## Portfolio Projects

The following projects from the portfolio are featured:

| Project | Tech Stack | Repository |
|---------|------------|------------|
| Fine-Tuning LLMs | PyTorch, LoRA | [fine-tuning-llm](https://github.com/vakanksha98/fine-tuning-of-LLM-using-Lora) |
| Brain Tumor Classification | TensorFlow, CNN, PSO | [brain-tumor](https://github.com/vakanksha98/brain-tumer-clasiification-using-pso) |
| CLTV Prediction | XGBoost, Random Forest | [cltv-prediction](https://github.com/vakanksha98/cltv-prediction) |
| Rainfall Prediction | Scikit-Learn | [rainfall-prediction](https://github.com/vakanksha98/-Rainfall-Prediction-Using-Random-Forest) |

## Contact

- **Email**: akanksha.verma@iitkgp.ac.in
- **LinkedIn**: [Akanksha Verma](https://www.linkedin.com/in/akanksha-verma-52bb57301)
- **GitHub**: [vakanksha98](https://github.com/vakanksha98)
- **Location**: Kharagpur, India

## License

MIT License - See [LICENSE](LICENSE) for details.