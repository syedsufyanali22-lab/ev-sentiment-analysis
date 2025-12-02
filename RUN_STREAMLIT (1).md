# 🚀 RUN STREAMLIT APP - STEP-BY-STEP GUIDE

## ⚡ FASTEST WAY (5 MINUTES)

### Step 1: Install Python Dependencies
```bash
pip install -r requirements.txt
```
**What it does**: Installs Streamlit, sentiment analysis libraries, and data collection tools
**Time**: 2-3 minutes
**Output**: You'll see packages installing...

---

### Step 2: Download Model Data (One-time only)
```bash
python -c "import nltk; nltk.download('vader_lexicon')"
```
**What it does**: Downloads VADER sentiment dictionary
**Time**: 1 minute
**Output**: You'll see "Downloaded successfully"

---

### Step 3: RUN THE APP! 🎉
```bash
streamlit run ev_sentiment_app.py
```
**What it does**: Starts the Streamlit server
**Output**: You'll see:
```
  You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://192.168.x.x:8501
```

---

### Step 4: Open Browser
**Automatically opens** OR manually go to: `http://localhost:8501`

✅ **You're done!** The app is running!

---

## 📱 USING THE APP

### 1. **Select Data Sources** (Left Sidebar)
```
☑ Reddit      ← Check to analyze Reddit posts
☑ Twitter     ← Check to analyze tweets
☑ YouTube     ← Check to analyze comments
```

### 2. **Configure Settings** (Optional)
```
Reddit Subreddits: "electricvehicles,teslamotors"
Twitter Keywords: "electric vehicles,EV,Tesla"
Post Limits: 30 (adjustable slider)
```

### 3. **Click "🔍 Fetch & Analyze Data"**
- First time: Will download AI models (5-10 min)
- Subsequent times: Instant (models cached)

### 4. **Wait for Analysis**
```
✓ Fetching Reddit data...
✓ Fetching Twitter data...
✓ Fetching YouTube data...
✓ Analyzing sentiment with all models...
```

### 5. **View Results**
Four tabs available:
- **📊 Dashboard**: Sentiment overview
- **🤖 Model Comparison**: F1 scores
- **📈 Analytics**: Detailed results
- **ℹ️ About**: Model info

---

## 💻 COMPLETE SETUP COMMANDS (Copy & Paste)

### For Windows:
```bash
# 1. Create virtual environment
python -m venv venv
venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download models
python -c "import nltk; nltk.download('vader_lexicon')"

# 4. Run app
streamlit run ev_sentiment_app.py
```

### For Mac/Linux:
```bash
# 1. Create virtual environment
python3 -m venv venv
source venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download models
python -c "import nltk; nltk.download('vader_lexicon')"

# 4. Run app
streamlit run ev_sentiment_app.py
```

---

## 🎬 WHAT HAPPENS FIRST TIME

**First Run Timeline:**

```
0:00 - You run: streamlit run ev_sentiment_app.py
0:05 - App interface loads
0:10 - You click "Fetch & Analyze"
0:15 - Models start downloading (~500MB total)
       ├─ DistilBERT (100MB)
       ├─ RoBERTa (200MB)
       └─ Other dependencies
3:00 - Models loaded and cached
3:05 - Data collection starts (Reddit/Twitter/YouTube)
3:15 - Sentiment analysis runs on all 4 models
3:30 - Results display! ✅
4:00 - You view dashboard and export results

TOTAL FIRST TIME: ~5-10 minutes
SUBSEQUENT TIMES: 30 seconds
```

---

## ✅ YOU'LL SEE THIS:

### Terminal Output:
```
  You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://192.168.x.x:8501
  
  Checking if app is running...
  
  2024-12-03 00:46:00.123 Thread _check_file_change_hook: running
```

### Browser Screen:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚡ Electric Vehicle Sentiment Analysis Platform
Analyzing EV sentiment across Reddit, Twitter, and YouTube with multiple LLMs
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Left Sidebar]
⚙️ Configuration
✓ Reddit
✓ Twitter
✓ YouTube
[🔍 Fetch & Analyze Data Button]

[Main Area - 4 Tabs]
📊 Dashboard | 🤖 Model Comparison | 📈 Analytics | ℹ️ About
```

---

## 🎯 QUICK DEMO (No API Keys Needed!)

The app **works with demo data out of the box**. No API configuration needed!

```
1. Install: pip install -r requirements.txt
2. Run: streamlit run ev_sentiment_app.py
3. Open browser: http://localhost:8501
4. Click: "Fetch & Analyze Data"
5. Wait: ~2 minutes for first run
6. Enjoy: See real sentiment analysis results!
```

---

## 🔧 TROUBLESHOOTING FIRST RUN

### Problem: Command not found: streamlit
**Solution:**
```bash
# Reinstall Streamlit
pip install streamlit --upgrade

# Or use:
python -m streamlit run ev_sentiment_app.py
```

### Problem: "No module named 'vaderSentiment'"
**Solution:**
```bash
# Reinstall requirements
pip install -r requirements.txt --upgrade
```

### Problem: "Transformers module not found"
**Solution:**
```bash
# Install Hugging Face Transformers
pip install transformers torch
```

### Problem: App takes too long loading models
**Solution:**
- ✅ This is **normal first time** (downloading 500MB models)
- ✅ Subsequent runs cached and fast
- ✅ Wait 5-10 minutes first time

### Problem: Browser doesn't open automatically
**Solution:**
- Manually copy URL from terminal
- Paste into browser: `http://localhost:8501`

### Problem: "ModuleNotFoundError: No module named 'praw'"
**Solution:**
```bash
# Reddit API not installed
pip install praw
pip install -r requirements.txt  # Install all
```

---

## 📊 WHAT YOU'LL ANALYZE

### Demo Data (Works without APIs):
```
Reddit Posts:
- "Tesla Model 3 is amazing!"
- "Range on my EV is disappointing"
- "Charging infrastructure needs work"

Twitter Tweets:
- "Just got my new EV! 🚗⚡"
- "Why are EVs so expensive?"
- "Love the silent driving"

YouTube Comments:
- "This EV review is detailed!"
- "Battery degradation seems concerning"
- "Impressed by efficiency!"
```

### Analysis Output:
```
📊 RESULTS
━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Analyzed: 15 posts/tweets/comments

Sentiment Distribution:
- Positive: 8 (53%)
- Negative: 4 (27%)
- Neutral:  3 (20%)

Model Performance:
1. RoBERTa    F1: 0.857 ⭐
2. DistilBERT F1: 0.831
3. VADER      F1: 0.712
4. TextBlob   F1: 0.684
```

---

## 🌐 ENABLE REAL DATA (Optional - 10 min setup)

To analyze real EV discussions instead of demo data:

### 1. Reddit API (2 minutes)
```bash
# Go to: https://www.reddit.com/prefs/apps
# Create "script" app
# Copy client_id and client_secret
# Add to .streamlit/secrets.toml:
REDDIT_CLIENT_ID = "your-id"
REDDIT_CLIENT_SECRET = "your-secret"
```

### 2. Twitter API (2 minutes)
```bash
# Go to: https://developer.twitter.com/
# Create app and get Bearer Token
# Add to .streamlit/secrets.toml:
TWITTER_BEARER_TOKEN = "your-token"
```

### 3. YouTube API (2 minutes)
```bash
# Go to: https://console.cloud.google.com/
# Enable YouTube Data API v3
# Get API Key
# Add to .streamlit/secrets.toml:
YOUTUBE_API_KEY = "your-key"
```

Then restart: `streamlit run ev_sentiment_app.py`

**See `API_SETUP.md` for detailed instructions**

---

## 🎮 INTERACTIVE FEATURES

### Dashboard Tab:
- ✅ Click metrics for details
- ✅ Hover over charts for values
- ✅ Sentiment pie chart (interactive)
- ✅ Platform comparison (bar chart)

### Model Comparison Tab:
- ✅ Side-by-side F1 scores
- ✅ Precision vs Recall comparison
- ✅ Rankings table
- ✅ Detailed metrics

### Analytics Tab:
- ✅ View sample results
- ✅ Scroll through analyzed posts
- ✅ Download CSV button
- ✅ Export full results

### About Tab:
- ✅ Model descriptions
- ✅ Metric explanations
- ✅ Best practices
- ✅ Use cases

---

## 💾 EXPORT RESULTS

### Download CSV:
```
1. Go to: 📈 Analytics tab
2. Click: "📥 Download Results as CSV"
3. File saves: ev_sentiment_YYYYMMDD_HHMMSS.csv
4. Open in Excel/Google Sheets
```

### CSV Contains:
```
text,platform,sentiment,VADER,TextBlob,DistilBERT,RoBERTa,score
"Tesla is great!",Reddit,POSITIVE,POSITIVE,POSITIVE,POSITIVE,POSITIVE,100
"EV charging sucks",Twitter,NEGATIVE,NEGATIVE,NEGATIVE,NEGATIVE,NEGATIVE,50
...
```

---

## 🔄 KEEP APP RUNNING

### Keep Terminal Open
- Don't close terminal window
- App runs while terminal is open
- Close terminal to stop app

### Stop App
```bash
# Press in terminal:
Ctrl + C   (or Cmd + C on Mac)
```

### Restart App
```bash
streamlit run ev_sentiment_app.py
```

### Run in Background (Advanced)
```bash
# Linux/Mac:
nohup streamlit run ev_sentiment_app.py &

# Windows (PowerShell):
Start-Process streamlit -ArgumentList "run", "ev_sentiment_app.py"
```

---

## 🌐 SHARE THE APP

### Access from Another Computer (Same Network):
```
1. Get your IP: 
   - Windows: ipconfig (look for IPv4)
   - Mac/Linux: ifconfig (look for inet)

2. Share: http://YOUR-IP:8501

3. Other users can access from their browser!
```

### Access from Internet (Advanced):
```bash
# Option 1: Deploy to Streamlit Cloud (easy)
# - Push to GitHub
# - Connect to Streamlit Cloud
# - Instant public URL

# Option 2: Use ngrok (tunneling)
pip install pyngrok
ngrok http 8501
# Share the public URL!
```

---

## 📈 PERFORMANCE TIPS

### Make It Faster:
```python
# Reduce post limit in sidebar
# Instead of 100, try 30 posts

# Skip YouTube (slowest)
# Just use Reddit + Twitter

# Use faster models only
# VADER is instant
# Uncheck slow models
```

### On First Run:
- ⏳ First model download: 5-10 minutes (one-time)
- ✅ Cached after first run
- ⚡ Subsequent runs: instant

### On Subsequent Runs:
- Models already cached
- Just data collection + analysis
- Usually 30 seconds total

---

## 📚 NEXT STEPS

### Immediate (Now):
1. ✅ Run: `streamlit run ev_sentiment_app.py`
2. ✅ Open: `http://localhost:8501`
3. ✅ Click: "Fetch & Analyze Data"
4. ✅ View: Results dashboard

### Short-term (This Week):
1. ✅ Configure Reddit API (2 min)
2. ✅ Configure Twitter API (2 min)
3. ✅ Run with real data
4. ✅ Analyze 1000+ posts

### Medium-term (This Month):
1. ✅ Deploy to Streamlit Cloud
2. ✅ Share with team
3. ✅ Track trends over time
4. ✅ Export and analyze results

---

## 🆘 STILL STUCK?

### Check These Files:
1. **SETUP_GUIDE.md** - Detailed installation
2. **QUICK_REFERENCE.md** - Commands
3. **PROJECT_SUMMARY.md** - Overview
4. **API_SETUP.md** - API configuration

### Common Issues:
```
Issue: "Port 8501 already in use"
Fix: streamlit run ev_sentiment_app.py --server.port 8502

Issue: "Out of memory"
Fix: Reduce post limit (slider) from 100 to 30

Issue: "Models downloading slowly"
Fix: Normal first time, be patient (~10 min)

Issue: "No internet connection needed?"
Fix: Correct! Works offline with demo data
```

---

## ✨ YOU'RE READY!

```bash
# Just 3 commands:
pip install -r requirements.txt
python -c "import nltk; nltk.download('vader_lexicon')"
streamlit run ev_sentiment_app.py

# Then open your browser to: http://localhost:8501
# Enjoy! 🚀
```

---

**Happy Analyzing!** ⚡🤖📊

---

**Version**: 1.0  
**Status**: ✅ Ready to Run  
**Date**: December 2024
