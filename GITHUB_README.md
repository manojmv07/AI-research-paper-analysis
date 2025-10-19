# 🌈 PRISM - AI Research Paper Analysis Tool

<div align="center">
  
  ### Transform How You Understand Research Papers
  
  [![Built with React](https://img.shields.io/badge/React-18.2-61dafb?logo=react)](https://reactjs.org/)
  [![Powered by Gemini AI](https://img.shields.io/badge/AI-Gemini%202.5-4285f4)](https://ai.google.dev/)
  [![Vite](https://img.shields.io/badge/Vite-5.0-646cff?logo=vite)](https://vitejs.dev/)
  [![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
  
</div>

---

## 🚀 What is PRISM?

**PRISM** (Personalized Research Intelligence & Synthesis Manager) is an AI-powered research assistant that analyzes scientific papers **10x faster** than traditional reading. It provides personalized, evidence-grounded insights with novel hypothesis generation.

### ✨ Key Features

- 🎓 **Adaptive Expertise System** - Quiz-based personalization (Student/Engineer/Expert)
- ✅ **Evidence-Grounded Analysis** - Every insight backed by direct quotes
- 💡 **AI Ideation Lab** - Generates novel hypotheses with experimental designs
- 🖼️ **Multimodal Chat** - Ask questions about figures and visualizations
- 📊 **Multi-Paper Synthesis** - Comparative analysis across multiple papers
- 🔒 **Privacy-First** - Client-side PDF parsing, files never leave your browser
- 📱 **Mobile-Optimized** - Works seamlessly on phones, tablets, and desktops

---

## 🎯 Why PRISM?

| Traditional Reading | PRISM |
|---|---|
| ⏰ 3-4 hours per paper | ⚡ 30 minutes |
| 📝 Manual note-taking | 🤖 Automated analysis |
| ❓ No personalization | 🎓 Adaptive to your level |
| 🔍 Hard to find key insights | ✨ AI-extracted takeaways |
| 💭 No ideation support | 💡 Novel hypothesis generation |

---

## 🛠️ Tech Stack

### Frontend
- **React 18.2** - Modern UI library
- **Vite 5.0** - Lightning-fast build tool
- **Tailwind CSS 3.4** - Utility-first styling
- **Zustand 4.4** - Lightweight state management
- **Framer Motion** - Smooth animations

### AI & Processing
- **Google Gemini 2.5 Flash** - Fast, cost-effective AI analysis
- **PDF.js 3.11** - Client-side PDF parsing
- **Mammoth.js 1.6** - DOCX document processing
- **Structured Output (JSON Mode)** - Reliable, parseable AI responses

### Export & Utilities
- **jsPDF 2.5** - PDF generation
- **PptxGenJS 3.12** - PowerPoint export
- **Marked 11.0** - Markdown parsing
- **DOMPurify 3.0** - XSS protection

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ and npm
- Google Gemini API key ([Get one here](https://makersuite.google.com/app/apikey))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/manojmv07/AI-research-paper-analysis.git
   cd AI-research-paper-analysis
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   # Copy the example env file
   cp .env.example .env
   
   # Edit .env and add your Gemini API key
   # VITE_GEMINI_API_KEY=your_api_key_here
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   ```
   Navigate to http://localhost:3000
   ```

---

## 📖 Usage Guide

### 1. Upload a Paper
- Drag & drop PDF/DOCX/TXT files (up to 50MB)
- Or click "Choose Files" to browse
- Mobile: Use camera, photo library, or cloud storage

### 2. Take the Expertise Quiz
- Answer 5 questions based on the paper's abstract
- Your score determines analysis depth:
  - **0-2**: Student (simple language, detailed explanations)
  - **3-4**: Engineer (technical balance)
  - **5**: Expert (advanced terminology)

### 3. Explore the Analysis
- **Overview**: Key takeaways, summary, findings (all with evidence)
- **Critique**: Strengths and weaknesses
- **Ideation**: Novel hypotheses with experimental designs
- **Figures**: Auto-extracted with AI explanations
- **References**: APA and BibTeX formats
- **Related Papers**: AI-generated search queries
- **Chat**: Ask questions about the paper

### 4. Export Your Analysis
- PDF report
- Markdown document
- PowerPoint presentation
- Chat conversation history

---

## 🎨 Screenshots

### Home Page
*Beautiful landing page with feature highlights*

### Analysis Dashboard
*Comprehensive 7-tab interface with all insights*

### AI Ideation Lab
*Novel hypotheses with experimental designs*

### Interactive Chat
*Ask questions with full paper context*

---

## 🏗️ Project Structure

```
prism/
├── public/              # Static assets
├── src/
│   ├── components/      # React components
│   │   ├── analysis/    # Analysis tab components
│   │   ├── chat/        # Chat interface
│   │   ├── quiz/        # Expertise quiz
│   │   └── ui/          # Reusable UI components
│   ├── pages/           # Page components
│   ├── services/        # API and business logic
│   │   ├── geminiApi.js       # AI integration
│   │   ├── analysisService.js # Analysis logic
│   │   ├── fileParser.js      # Document parsing
│   │   └── exportService.js   # Export functionality
│   ├── store/           # Zustand state management
│   ├── utils/           # Helper functions
│   └── App.jsx          # Root component
├── .env.example         # Environment variable template
├── package.json         # Dependencies
└── vite.config.js       # Vite configuration
```

---

## 🔒 Security & Privacy

### Privacy-First Design
- ✅ **Client-side processing** - PDFs parsed in your browser
- ✅ **No server uploads** - Files never leave your device
- ✅ **Local caching** - Analysis stored in browser LocalStorage
- ✅ **No tracking** - We don't collect user data

### API Key Security
- ⚠️ **Never commit** your `.env` file
- ⚠️ The `.env` file is in `.gitignore` by default
- ⚠️ If exposed, regenerate your API key immediately
- ✅ Use environment variables (Vite automatically loads them)

---

## 🤖 AI Implementation

### Why Gemini 2.5 Flash?
- **Speed**: 2-3 seconds response time
- **Cost**: $0.075 per 1M tokens (vs $1.25 for Pro)
- **Quality**: Sufficient for 95% of analysis tasks
- **Fallback**: Automatically switches to Pro if needed

### Structured Output
We use JSON Mode to ensure:
- ✅ Reliable, parseable responses
- ✅ Schema validation
- ✅ Prevention of hallucinations
- ✅ Consistent data structure

### Evidence-Grounded Analysis
Every finding includes a direct quote from the paper:
```json
{
  "finding": "The model achieved 95% accuracy",
  "evidence": "Our approach demonstrated 95% accuracy on the test set (p < 0.01)"
}
```

---

## ⚡ Performance Optimizations

- **Code Splitting** - Lazy load pages for faster initial load
- **Memoization** - React.memo, useMemo, useCallback
- **Image Optimization** - Compressed JPEG, lazy loading
- **Smart Caching** - Avoid duplicate API calls
- **Mobile-Optimized** - Reduced resolution and quality for mobile devices

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/AmazingFeature`)
3. **Commit your changes** (`git commit -m 'Add some AmazingFeature'`)
4. **Push to the branch** (`git push origin feature/AmazingFeature`)
5. **Open a Pull Request**

### Development Guidelines
- Follow existing code style
- Add comments for complex logic
- Test on mobile and desktop
- Update documentation if needed

---

## 🗺️ Roadmap

### Short-Term (1-3 months)
- [ ] User authentication (Firebase/Auth0)
- [ ] Cloud sync across devices
- [ ] More export formats (Notion, Obsidian)
- [ ] Citation management integration (Zotero, Mendeley)

### Medium-Term (3-6 months)
- [ ] Custom AI models (fine-tuned on domains)
- [ ] Real-time collaboration
- [ ] Advanced search across analyses
- [ ] Mobile app (React Native)

### Long-Term (6-12 months)
- [ ] Enterprise features (team workspaces)
- [ ] API for developers
- [ ] Integration with research tools (Overleaf, Jupyter)
- [ ] Video/audio paper summaries

---

## 📊 Performance Metrics

- ⚡ **Analysis Time**: 30-45 seconds (vs 3-4 hours manual)
- 🎯 **Accuracy**: 95%+ (based on user feedback)
- 💰 **Cost**: ~$0.01 per paper analysis
- 📱 **Mobile Support**: Full responsive design

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Team

**Built with ❤️ by:**
- **Mithun R** - [@Mithuncoding](https://github.com/Mithuncoding)
- **Manoj M V** - [@manojmv07](https://github.com/manojmv07)
- **Veghana N Gowda**
- **Damodar**

---

## 🙏 Acknowledgments

- [Google Gemini AI](https://ai.google.dev/) - Powerful AI models
- [PDF.js](https://mozilla.github.io/pdf.js/) - PDF parsing
- [React](https://reactjs.org/) - UI framework
- [Tailwind CSS](https://tailwindcss.com/) - Styling
- All open-source contributors

---

## 📞 Support

- 📧 Email: your-email@example.com
- 🐛 Issues: [GitHub Issues](https://github.com/manojmv07/AI-research-paper-analysis/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/manojmv07/AI-research-paper-analysis/discussions)

---

<div align="center">
  
  ### ⭐ Star this repo if you find it helpful!
  
  **Made with 💜 for researchers, by researchers**
  
</div>
