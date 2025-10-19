## Hi there 👋

<!--
**usmannurainiyaman/Usmannurainiyaman** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:
/* Simple responsive portfolio with theme toggle */

/* Reset & base */
:root{
  --bg: #ffffff;
  --text: #1a1a1a;
  --muted: #555;
  --card: #f7f7f8;
  --accent: #0b5fff;
}

body.dark{
  --bg: #0b0f1a;
  --text: #e6eef8;
  --muted: #aab3c6;
  --card: #0f1724;
  --accent: #5ea3ff;
}

*{box-sizing:border-box}
html,body{height:100%}
body{
  margin:0;
  font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  background:var(--bg);
  color:var(--text);
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
  line-height:1.5;
}

/* layout */
.container{max-width:980px;margin:0 auto;padding:24px}
.site-header{border-bottom:1px solid rgba(0,0,0,0.06);background:linear-gradient(180deg, rgba(0,0,0,0.02), transparent)}
.header-inner{display:flex;align-items:center;justify-content:space-between;padding:18px 0}
.branding h1{margin:0;font-size:1.4rem}
.tagline{margin:4px 0 0;color:var(--muted)}

/* controls */
.controls{display:flex;gap:12px;align-items:center}
.btn{background:var(--accent);color:white;padding:8px 12px;border-radius:6px;text-decoration:none;font-weight:600}
#theme-toggle{background:transparent;border:1px solid rgba(0,0,0,0.06);padding:8px;border-radius:8px;cursor:pointer}

/* cards */
.card{background:var(--card);padding:18px;border-radius:10px;margin-top:18px;box-shadow:0 6px 18px rgba(0,0,0,0.04)}
.skills-grid{list-style:none;padding:0;display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px;margin:12px 0}
.skills-grid li{background:transparent;padding:8px;border-radius:6px;border:1px dashed rgba(0,0,0,0.06);text-align:center;color:var(--text)}

/* projects */
.project-list{display:grid;gap:12px}
.project{padding:12px;border-radius:8px;background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent)}

/* footer */
.site-footer{padding:18px 0;text-align:center;color:var(--muted);margin-top:28px}

/* responsive */
@media (max-width:640px){
  .header-inner{flex-direction:column;align-items:flex-start;gap:8px}
  .controls{width:100%;justify-content:space-between}
}
- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
