# 🌐 Website Analyzer

A 100% free, no-API-required tool that analyzes website content and provides instant insights. No subscriptions, no API keys, no limits!

## 🌟 Features

- **🚀 Instant Analysis**: Get comprehensive website insights within seconds
- **💯 100% Free**: No API keys, no subscriptions, no hidden costs
- **🔍 Content Extraction**: Automatically extracts and cleans website content
- **📊 Multiple Analysis Types**: Choose from summary, key points, statistics, or raw content
- **🌐 Universal Compatibility**: Works with any publicly accessible website
- **🎯 Simple Interface**: User-friendly Gradio web interface
- **📱 Always Available**: Accessible from any device with a web browser

## 🛠️ Technology Stack

- **Python 3.8+**: Core programming language
- **BeautifulSoup4**: HTML parsing and content extraction
- **Requests**: HTTP requests for website loading
- **Gradio**: Beautiful web interface
- **Playwright**: Advanced website rendering (fallback option)
- **No External APIs**: Completely self-contained and free

## 📋 Prerequisites

- Python 3.8 or higher
- Internet connection
- Web browser

## 🚀 Quick Start

### Google Colab (Recommended)

1. **Open the Notebook**:
   ```bash
   Upload Website_Analyzer.ipynb to Google Colab

   Run All Cells:

Runtime → Run all
Use the Web Interface:

The Gradio app will launch with a public URL

Share the link with others to collaborate

Local Installation


Install Dependencies:

pip install beautifulsoup4 requests gradio playwright

Install Playwright Browsers:
playwright install

Run the Application:
python website_analyzer.py


or run the Jupyter notebook:
jupyter notebook Website_Analyzer.ipynb
📖 How to Use
Open the Application: Launch the Gradio interface

Enter Website URL: Type the full website URL (include https://)

Choose Analysis Type: Select what type of analysis you want

Click Analyze: Press the "Analyze" button

Get Results: Receive organized analysis in seconds

Analysis Types Available:
Type	Description	Best For
📋 Summary	Extracts and shows key content	Quick overviews
🎯 Key Points	Identifies main topics and headings	Content analysis
📊 Statistics	Shows word count, links, images	SEO analysis
📄 Content	Displays raw extracted content	Full content review
🎯 Example Use Cases
Content Analysis
url
https://en.wikipedia.org/wiki/Artificial_intelligence
Get quick summaries of educational content

Competitor Research
url
https://www.technologyreview.com
Analyze competitor website structure and content

SEO Analysis
url
https://github.com
Check website statistics and content organization

News Monitoring
url
https://news.ycombinator.com
Track trending topics and content patterns

🏗️ How It Works
text
Website URL → Content Fetching → HTML Parsing → Analysis → Formatted Results
     ↓             ↓              ↓             ↓           ↓
   Input       Requests/      BeautifulSoup  Pattern    Markdown
               Playwright                    Matching   Output
📊 Sample Output
Summary Analysis:
text
📋 Summary:

This website discusses artificial intelligence advancements in 2024, covering machine learning breakthroughs, ethical considerations, and industry applications. The content focuses on recent developments in neural networks and AI safety research.

Main topics include deep learning innovations, natural language processing improvements, and the impact of AI on various industries including healthcare, finance, and transportation.


Statistics Analysis:
📊 Website Statistics:

- Words: 2,458
- Paragraphs: 45
- Links: 128
- Images: 23
- Estimated reading time: 12 minutes
⚡ Performance
Speed: Results in 3-10 seconds

Reliability: Multiple fallback mechanisms

Accuracy: Real website content analysis

Scalability: Handles websites of various sizes

Availability: 100% uptime (no external dependencies)

🐛 Known Limitations
Cannot access password-protected websites

May struggle with heavily JavaScript-dependent sites

Content extraction quality varies by website structure

Some websites may block automated access attempts

🔧 Troubleshooting
Common Issues & Solutions:
"Could not extract content":

Check if website is publicly accessible

Try including https:// in the URL

Verify internet connection

Slow loading:

Some large websites may take longer to analyze

Use the summary option for quicker results

Content not formatted well:

This is normal for some website structures

Try the "Key Points" analysis instead

Installation Issues:
# If you encounter package conflicts:
pip install --upgrade pip
pip install --force-reinstall beautifulsoup4 requests

# For Playwright issues:
playwright install chromium


📜 License
This project is licensed under the MIT License - see the LICENSE file for details.

🙏 Acknowledgments
BeautifulSoup team for excellent HTML parsing library

Requests team for simple HTTP functionality

Gradio team for amazing web interface framework

Playwright team for advanced browser automation

Python community for incredible open-source tool