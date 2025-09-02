# Company Analyzer

A powerful Python tool that automatically analyzes any company's website to generate comprehensive business profiles for meeting preparation and competitive research.

## 🚀 Features

- **Universal Compatibility**: Works with any company website
- **Auto-Discovery**: Intelligently finds important pages (about, services, contact, work, team, etc.)
- **AI-Powered Analysis**: Uses OpenAI GPT to generate meeting-ready business insights
- **Flexible Usage**: Command-line interface and programmatic API
- **Smart Content Extraction**: Cleans and processes website content automatically
- **Multiple Output Formats**: Console output, text files, and structured data

## 📋 Quick Start

### Installation
```bash
git clone https://github.com/Burberry0/company-analyzer.git
cd company-analyzer
pip install -r requirements.txt
```

### Basic Usage
```bash
# Analyze any company with AI summary
python generate_summary.py https://stripe.com

# Quick content preview
python show_content.py https://openai.com --pages 3

# Link analysis only
python main.py https://github.com
```

### Programmatic Usage
```python
from main import analyze_company

# Complete analysis
summary = analyze_company(
    url="https://company.com",
    max_pages=6,
    use_ai=True
)
print(summary)
```

## 🎯 Use Cases

- **Pre-meeting Research**: Understand prospects before business calls
- **Competitive Analysis**: Research competitors and market players
- **Due Diligence**: Analyze potential partners or acquisition targets
- **Market Research**: Understand industry players and trends
- **Sales Preparation**: Get insights for prospect qualification

## 📊 What It Analyzes

The tool automatically discovers and analyzes:

- **About/Company pages** - Mission, vision, history
- **Services/Solutions** - What the company offers
- **Contact information** - How to reach them
- **Work/Portfolio** - Past projects and clients
- **Team/Leadership** - Key people and structure
- **Approach/Methodology** - How they work
- **Blog/News** - Recent updates and insights

## 🤖 AI-Powered Insights

Generates comprehensive profiles covering:
1. Company Overview & Mission
2. Years of Experience & Track Record
3. Core Services & Expertise
4. Technology Stack & Approach
5. Target Market & Clientele
6. Notable Projects & Portfolio
7. Business Philosophy & Methodology
8. Geographic Presence & Team Structure
9. Key Differentiators & Competitive Advantages
10. Recent News & Updates

## ⚙️ Configuration

### OpenAI API (Optional)
Create a `.env` file for AI-powered summaries:
```bash
echo "OPENAI_API_KEY=your_key_here" > .env
```

### Command Line Options
```bash
# Full analysis with custom options
python generate_summary.py https://company.com --pages 5 --output analysis.txt

# Skip AI for manual summary
python generate_summary.py https://company.com --no-ai

# Show help
python generate_summary.py --help
```

## 📁 Project Structure

```
company-analyzer/
├── main.py                 # Core functionality
├── generate_summary.py     # Full analysis tool
├── show_content.py         # Content preview tool
├── example_variable_url.py # Usage examples
├── USAGE.md               # Detailed documentation
├── requirements.txt       # Dependencies
└── *.txt                 # Generated profiles
```

## 🔧 Dependencies

- `requests` - HTTP requests and web scraping
- `beautifulsoup4` - HTML parsing and content extraction
- `openai` - AI-powered analysis (optional)
- `python-dotenv` - Environment variable management

## 📖 Documentation

See [USAGE.md](USAGE.md) for comprehensive documentation and examples.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- **Repository**: https://github.com/Burberry0/company-analyzer
- **Issues**: https://github.com/Burberry0/company-analyzer/issues

---

**Transform hours of manual research into minutes of automated analysis!**
