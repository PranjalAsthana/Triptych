# 🎬📚🎵 Triptych
 
**Tailored Suggestions, Crafted from Your Preferences**
 
Triptych is one home for three recommenders: movies, books and songs. Pick what you're in the mood for and get suggestions based on what you already like.
 
![Triptych home page](screenshot.png)
 
## ✨ What's inside
 
| App | Recommends | Tagline |
| --- | --- | --- |
| 🎬 **[PickFlicks](https://pickflicks.streamlit.app/)** | Movies | Unveil Cinematic Choices On Demand |
| 📚 **[PlotPilot](https://plotpilot.streamlit.app/)** | Books | Navigate Stories, Delve into Genres |
| 🎵 **[GrooveGalaxy](https://groovegalaxy.streamlit.app/)** | Songs | Find Songs, Explore Artists, Discover Your Groove |
 
## 🕹️ Usage
 
1. 🏠 Open the Triptych home page.
2. 👆 Choose PickFlicks, PlotPilot or GrooveGalaxy.
3. 🎯 Explore your recommendations.
 
## 🧠 How it works
 
Triptych is the landing page, and each recommender covers one type of content using machine learning.
 
The song recommender, for example, compares lyrics using TF-IDF and cosine similarity, then shows the five closest matches with album art from Spotify. See the [GrooveGalaxy repository](https://github.com/PranjalAsthana/GrooveGalaxy) for details.
 
## 🛠️ Built with
 
- 🐍 Python
- 🎈 [Streamlit](https://streamlit.io/)
 
## 🏁 Run it locally
 
```bash
git clone https://github.com/PranjalAsthana/Triptych.git
cd Triptych
pip install streamlit
streamlit run redirectpage.py
```
 
Streamlit prints a local URL, usually `http://localhost:8501`.
 
## 👤 Author
 
Made by [Pranjal Asthana](https://github.com/PranjalAsthana). If you like Triptych, consider giving the repo a star ⭐
 
