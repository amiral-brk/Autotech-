[index.html](https://github.com/user-attachments/files/36888292/index.html)
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AutoTech Study — Révision Auto Bloc 2</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500;600&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg:#0a0a0f; --surface:#12121a; --surface2:#1a1a26; --border:#2a2a3f;
  --accent:#e8b84b; --accent2:#4b8be8; --red:#e84b4b; --green:#4be87a;
  --pneu:#3fd6c8; --legis:#f06aa8;
  --text:#e8e8f0; --text-dim:#7a7a9a;
  --common:#9a9aaa; --rare:#4b8be8; --epic:#a44be8; --legendary:#e8b84b;
}
*{margin:0;padding:0;box-sizing:border-box;}
body{background:var(--bg);color:var(--text);font-family:'DM Sans',sans-serif;min-height:100vh;overflow-x:hidden;}
body::before{content:'';position:fixed;inset:0;background-image:linear-gradient(rgba(232,184,75,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(232,184,75,0.03) 1px,transparent 1px);background-size:40px 40px;pointer-events:none;z-index:0;}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:100;background:rgba(10,10,15,0.92);backdrop-filter:blur(20px);border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;padding:0 1.5rem;height:60px;gap:1rem;}
.nav-logo{font-family:'Bebas Neue',sans-serif;font-size:1.5rem;letter-spacing:3px;color:var(--accent);white-space:nowrap;}
.nav-tabs{display:flex;gap:4px;flex-wrap:wrap;}
.nav-tab{padding:7px 14px;border-radius:8px;border:none;cursor:pointer;font-family:'DM Sans',sans-serif;font-size:0.8rem;font-weight:600;letter-spacing:1px;text-transform:uppercase;transition:all 0.2s;background:transparent;color:var(--text-dim);}
.nav-tab:hover{color:var(--text);background:var(--surface2);}
.nav-tab.active{background:var(--accent);color:#000;}
.nav-right{display:flex;align-items:center;gap:8px;}
.nav-coins{display:flex;align-items:center;gap:6px;font-family:'JetBrains Mono',monospace;font-size:0.95rem;font-weight:700;color:var(--accent);background:rgba(232,184,75,0.1);border:1px solid rgba(232,184,75,0.3);padding:5px 14px;border-radius:30px;transition:all 0.3s;white-space:nowrap;}
.nav-coins.bump{animation:coinBump 0.4s ease;}
@keyframes coinBump{0%,100%{transform:scale(1);}50%{transform:scale(1.2);color:#fff;}}

/* COIN TOAST */
.coin-toast{position:fixed;top:70px;right:2rem;z-index:999;background:rgba(232,184,75,0.15);border:1px solid rgba(232,184,75,0.5);color:var(--accent);font-family:'JetBrains Mono',monospace;font-weight:700;font-size:1rem;padding:8px 18px;border-radius:20px;pointer-events:none;opacity:0;}
.coin-toast.show{animation:toastAnim 1.8s ease forwards;}
@keyframes toastAnim{0%{opacity:0;transform:translateY(0);}15%{opacity:1;transform:translateY(-8px);}70%{opacity:1;transform:translateY(-14px);}100%{opacity:0;transform:translateY(-24px);}}

/* STREAK */
@keyframes fireGrow{0%,100%{transform:scale(1);}50%{transform:scale(1.3);}}
.streak-badge{background:rgba(232,184,75,0.1);border:1px solid rgba(232,184,75,0.3);padding:5px 12px;border-radius:20px;font-family:'JetBrains Mono',monospace;font-size:0.8rem;font-weight:700;color:var(--accent);display:flex;align-items:center;gap:5px;}
.streak-badge.hot{background:rgba(232,100,30,0.2);border-color:rgba(232,100,30,0.6);color:#ff7a30;}
.streak-badge.fire{background:rgba(232,50,10,0.25);border-color:rgba(232,50,10,0.7);color:#ff4500;}
.streak-fire{display:inline-block;}
.streak-fire.animate{animation:fireGrow 0.5s ease;}

/* MAIN */
main{padding-top:80px;min-height:100vh;position:relative;z-index:1;}
.screen{display:none;padding:1.5rem;max-width:920px;margin:0 auto;}
.screen.active{display:block;}

/* SUBJECT SELECT (home) */
.hero{text-align:center;padding:2rem 0 1.5rem;}
.hero h1{font-family:'Bebas Neue',sans-serif;font-size:clamp(2.5rem,7vw,5rem);letter-spacing:5px;line-height:1;background:linear-gradient(135deg,var(--accent),#fff 60%,var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.hero p{color:var(--text-dim);margin-top:0.75rem;font-size:1rem;}
.stats-bar{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin:1.5rem 0;}
.stat-card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:1.2rem;text-align:center;position:relative;overflow:hidden;}
.stat-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:var(--accent);}
.stat-number{font-family:'Bebas Neue',sans-serif;font-size:2.2rem;color:var(--accent);letter-spacing:2px;}
.stat-label{color:var(--text-dim);font-size:0.75rem;text-transform:uppercase;letter-spacing:1px;margin-top:4px;}
.subject-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1.5rem;margin-top:1rem;}
.subject-card{background:var(--surface);border:2px solid var(--border);border-radius:24px;padding:2.5rem 2rem;text-align:center;cursor:pointer;transition:all 0.3s;position:relative;overflow:hidden;}
.subject-card::before{content:'';position:absolute;inset:0;opacity:0;transition:opacity 0.3s;}
.subject-card.meca{border-color:rgba(75,139,232,0.4);}
.subject-card.meca::before{background:linear-gradient(135deg,rgba(75,139,232,0.08),transparent);}
.subject-card.meca:hover{border-color:var(--accent2);transform:translateY(-6px);box-shadow:0 20px 60px rgba(75,139,232,0.2);}
.subject-card.meca:hover::before{opacity:1;}
.subject-card.thermo{border-color:rgba(232,75,75,0.4);}
.subject-card.thermo::before{background:linear-gradient(135deg,rgba(232,75,75,0.08),transparent);}
.subject-card.thermo:hover{border-color:#e84b4b;transform:translateY(-6px);box-shadow:0 20px 60px rgba(232,75,75,0.2);}
.subject-card.thermo:hover::before{opacity:1;}
.subject-card.pneu{border-color:rgba(63,214,200,0.4);}
.subject-card.pneu::before{background:linear-gradient(135deg,rgba(63,214,200,0.08),transparent);}
.subject-card.pneu:hover{border-color:var(--pneu);transform:translateY(-6px);box-shadow:0 20px 60px rgba(63,214,200,0.2);}
.subject-card.pneu:hover::before{opacity:1;}
.subject-card.legis{border-color:rgba(240,106,168,0.4);}
.subject-card.legis::before{background:linear-gradient(135deg,rgba(240,106,168,0.08),transparent);}
.subject-card.legis:hover{border-color:var(--legis);transform:translateY(-6px);box-shadow:0 20px 60px rgba(240,106,168,0.2);}
.subject-card.legis:hover::before{opacity:1;}
.subject-card.legis .subject-title{color:var(--legis);}
.subject-card.legis .subject-count{background:rgba(240,106,168,0.15);color:var(--legis);}
.subject-badge.legis{background:rgba(240,106,168,0.15);color:var(--legis);border:1px solid rgba(240,106,168,0.3);}
.warn-box{margin-top:0.9rem;padding:0.8rem 1rem;border-radius:12px;border:1px solid rgba(232,184,75,0.5);background:rgba(232,184,75,0.1);color:var(--accent);font-size:0.85rem;line-height:1.55;text-align:left;}
.save-bar{display:flex;justify-content:center;gap:0.75rem;flex-wrap:wrap;margin-top:1.8rem;}
.subject-icon{font-size:3.5rem;margin-bottom:1rem;display:block;}
.subject-title{font-family:'Bebas Neue',sans-serif;font-size:1.8rem;letter-spacing:3px;margin-bottom:0.5rem;}
.subject-card.meca .subject-title{color:var(--accent2);}
.subject-card.thermo .subject-title{color:#e87a4b;}
.subject-card.pneu .subject-title{color:var(--pneu);}
.subject-desc{color:var(--text-dim);font-size:0.85rem;line-height:1.5;}
.subject-count{display:inline-block;margin-top:1rem;font-family:'JetBrains Mono',monospace;font-size:0.75rem;padding:4px 12px;border-radius:20px;}
.subject-card.meca .subject-count{background:rgba(75,139,232,0.15);color:var(--accent2);}
.subject-card.thermo .subject-count{background:rgba(232,75,75,0.15);color:#e87a4b;}
.subject-card.pneu .subject-count{background:rgba(63,214,200,0.15);color:var(--pneu);}

/* MODE GRID */
.mode-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:1rem;}
.mode-card{background:var(--surface);border:1px solid var(--border);border-radius:20px;padding:1.5rem 1rem;text-align:center;cursor:pointer;transition:all 0.3s;position:relative;overflow:hidden;}
.mode-card:hover{border-color:var(--accent);transform:translateY(-4px);}
.mode-icon{font-size:2rem;margin-bottom:0.75rem;display:block;}
.mode-title{font-family:'Bebas Neue',sans-serif;font-size:1.2rem;letter-spacing:2px;color:var(--accent);margin-bottom:0.4rem;}
.mode-desc{color:var(--text-dim);font-size:0.8rem;line-height:1.4;}

/* DIFFICULTY */
.difficulty-select{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:1.5rem;margin-bottom:1.5rem;}
.difficulty-select h3{font-family:'Bebas Neue',sans-serif;font-size:1.1rem;letter-spacing:3px;color:var(--text-dim);margin-bottom:0.75rem;}
.diff-btns{display:flex;gap:0.6rem;flex-wrap:wrap;}
.diff-btn{flex:1;min-width:80px;padding:0.8rem 0.5rem;border-radius:10px;border:2px solid var(--border);background:var(--surface2);cursor:pointer;font-family:'DM Sans',sans-serif;font-weight:600;font-size:0.85rem;transition:all 0.2s;color:var(--text-dim);}
.diff-btn:hover{border-color:var(--accent);color:var(--text);}
.diff-btn.active{color:#000;font-weight:700;}
.diff-btn.easy.active{background:#4be87a;border-color:#4be87a;}
.diff-btn.normal.active{background:#e8b84b;border-color:#e8b84b;}
.diff-btn.hard.active{background:#e84b4b;border-color:#e84b4b;}

/* TIMER */
.timer-wrap{display:flex;align-items:center;gap:10px;}
.timer-circle{width:42px;height:42px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'JetBrains Mono',monospace;font-weight:700;font-size:0.95rem;border:3px solid var(--accent);color:var(--accent);transition:all 0.5s;flex-shrink:0;}
.timer-circle.warning{border-color:#e87a4b;color:#e87a4b;}
.timer-circle.danger{border-color:var(--red);color:var(--red);animation:timerPulse 0.5s infinite;}
@keyframes timerPulse{0%,100%{transform:scale(1);}50%{transform:scale(1.1);}}
.timer-circle.hidden{opacity:0;pointer-events:none;}

/* THEME SELECT */
.theme-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:0.75rem;margin-top:1rem;}
.theme-btn{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:1.2rem 1rem;cursor:pointer;transition:all 0.2s;text-align:left;display:flex;align-items:center;gap:0.75rem;}
.theme-btn:hover{border-color:var(--accent);background:rgba(232,184,75,0.05);}
.theme-btn.selected{border-color:var(--accent);background:rgba(232,184,75,0.08);}
.theme-emoji{font-size:1.8rem;flex-shrink:0;}
.theme-info h3{font-weight:600;font-size:0.9rem;margin-bottom:3px;}
.theme-info span{color:var(--text-dim);font-size:0.78rem;}
.theme-btn .check{width:20px;height:20px;border-radius:6px;border:2px solid var(--border);flex-shrink:0;display:flex;align-items:center;justify-content:center;transition:all 0.2s;font-size:0.75rem;margin-left:auto;}
.theme-btn.selected .check{background:var(--accent);border-color:var(--accent);color:#000;}
.all-themes-btn{width:100%;margin-top:0.75rem;background:linear-gradient(135deg,var(--accent),#f0a030);border:none;border-radius:14px;padding:1rem;font-family:'Bebas Neue',sans-serif;font-size:1.2rem;letter-spacing:3px;color:#000;cursor:pointer;transition:all 0.2s;}
.all-themes-btn:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(232,184,75,0.3);}
.start-selected-btn{width:100%;margin-top:0.5rem;background:var(--surface2);border:1px solid var(--border);border-radius:14px;padding:1rem;font-family:'Bebas Neue',sans-serif;font-size:1.1rem;letter-spacing:3px;color:var(--text-dim);cursor:pointer;transition:all 0.2s;}
.start-selected-btn.ready{background:linear-gradient(135deg,var(--accent2),var(--accent));border:none;color:#000;}
.start-selected-btn.ready:hover{transform:translateY(-2px);}

/* EXAM SELECT (thermo) */
.exam-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1rem;margin-top:1rem;}
.exam-card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:1.5rem;cursor:pointer;transition:all 0.2s;text-align:center;}
.exam-card:hover{border-color:#e87a4b;background:rgba(232,122,75,0.05);transform:translateY(-3px);}
.exam-year{font-family:'Bebas Neue',sans-serif;font-size:2rem;letter-spacing:3px;color:#e87a4b;}
.exam-label{color:var(--text-dim);font-size:0.8rem;margin-top:4px;}
.exam-count{font-family:'JetBrains Mono',monospace;font-size:0.7rem;color:#e87a4b;margin-top:8px;}

/* QUIZ HEADER */
.quiz-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:1.5rem;gap:0.75rem;}
.progress-wrap{flex:1;}
.progress-label{font-size:0.72rem;color:var(--text-dim);margin-bottom:5px;text-align:center;}
.progress-bar{height:5px;background:var(--surface2);border-radius:10px;overflow:hidden;}
.progress-fill{height:100%;background:linear-gradient(90deg,var(--accent2),var(--accent));border-radius:10px;transition:width 0.4s ease;}

/* QUESTION CARD */
.question-card{background:var(--surface);border:1px solid var(--border);border-radius:22px;padding:2rem;position:relative;overflow:hidden;animation:slideIn 0.3s ease;}
@keyframes slideIn{from{opacity:0;transform:translateY(16px);}to{opacity:1;transform:translateY(0);}}
.question-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(--accent2),var(--accent));}
.question-theme{font-size:0.72rem;text-transform:uppercase;letter-spacing:2px;color:var(--accent);font-weight:600;margin-bottom:0.75rem;}
.question-text{font-size:1.2rem;font-weight:500;line-height:1.6;margin-bottom:1.5rem;}

/* FLASHCARD */
.flashcard{background:var(--surface);border:1px solid var(--border);border-radius:22px;padding:2.5rem;text-align:center;min-height:240px;display:flex;flex-direction:column;justify-content:center;align-items:center;cursor:pointer;transition:all 0.3s;position:relative;overflow:hidden;}
.flashcard:hover{border-color:var(--accent);}
.flashcard-q{font-size:1.25rem;font-weight:500;line-height:1.6;}
.flashcard-a{display:none;color:var(--green);font-size:1rem;line-height:1.7;margin-top:1.2rem;padding-top:1.2rem;border-top:1px solid var(--border);text-align:left;}
.flashcard-a.show{display:block;}
.flip-hint{color:var(--text-dim);font-size:0.82rem;margin-top:0.75rem;}
.flashcard-actions{display:flex;gap:1rem;margin-top:1.2rem;}
.btn-correct{flex:1;padding:0.9rem;border-radius:12px;border:1px solid rgba(75,232,122,0.3);cursor:pointer;background:rgba(75,232,122,0.12);color:var(--green);font-size:0.95rem;font-weight:600;transition:all 0.2s;}
.btn-correct:hover{background:rgba(75,232,122,0.25);}
.btn-wrong{flex:1;padding:0.9rem;border-radius:12px;border:1px solid rgba(232,75,75,0.3);cursor:pointer;background:rgba(232,75,75,0.12);color:var(--red);font-size:0.95rem;font-weight:600;transition:all 0.2s;}
.btn-wrong:hover{background:rgba(232,75,75,0.25);}

/* MCQ */
.options-grid{display:grid;gap:0.65rem;}
.option-btn{padding:1rem 1.2rem;border-radius:12px;border:1px solid var(--border);background:var(--surface2);color:var(--text);text-align:left;cursor:pointer;font-size:0.9rem;font-family:'DM Sans',sans-serif;transition:all 0.2s;display:flex;align-items:flex-start;gap:0.75rem;line-height:1.5;}
.option-btn:hover:not(:disabled){border-color:var(--accent2);background:rgba(75,139,232,0.08);}
.option-btn.correct{border-color:var(--green);background:rgba(75,232,122,0.1);color:var(--green);}
.option-btn.wrong{border-color:var(--red);background:rgba(232,75,75,0.1);color:var(--red);}
.option-letter{width:26px;height:26px;border-radius:7px;background:var(--border);display:flex;align-items:center;justify-content:center;font-family:'JetBrains Mono',monospace;font-size:0.75rem;font-weight:700;flex-shrink:0;margin-top:1px;}

/* FILL IN THE BLANK */
.blank-question{font-size:1.15rem;font-weight:500;line-height:2;margin-bottom:1.5rem;}
.blank-input{display:inline-block;border:none;border-bottom:2px solid var(--accent);background:transparent;color:var(--accent);font-family:'DM Sans',sans-serif;font-size:1rem;font-weight:600;padding:2px 8px;min-width:120px;outline:none;text-align:center;transition:border-color 0.2s;}
.blank-input:focus{border-bottom-color:var(--accent2);}
.blank-input.correct-fill{border-bottom-color:var(--green);color:var(--green);}
.blank-input.wrong-fill{border-bottom-color:var(--red);color:var(--red);}
.blank-hint{font-size:0.8rem;color:var(--text-dim);margin-bottom:1rem;}
.blank-word-choice{display:flex;flex-wrap:wrap;gap:0.5rem;margin-bottom:1.2rem;}
.word-chip{padding:6px 14px;border-radius:20px;border:1px solid var(--border);background:var(--surface2);color:var(--text);cursor:pointer;font-size:0.85rem;font-weight:500;transition:all 0.2s;user-select:none;}
.word-chip:hover:not(.used){border-color:var(--accent2);background:rgba(75,139,232,0.1);color:var(--accent2);}
.word-chip.used{opacity:0.35;cursor:default;}
.blank-mode-tabs{display:flex;gap:8px;margin-bottom:1rem;}
.blank-mode-tab{padding:5px 14px;border-radius:20px;border:1px solid var(--border);background:var(--surface2);color:var(--text-dim);cursor:pointer;font-size:0.78rem;font-weight:600;transition:all 0.2s;}
.blank-mode-tab.active{border-color:var(--accent);color:var(--accent);background:rgba(232,184,75,0.08);}

/* OPEN */
.open-input{width:100%;padding:1.1rem;border-radius:12px;border:1px solid var(--border);background:var(--surface2);color:var(--text);font-family:'DM Sans',sans-serif;font-size:0.95rem;resize:vertical;min-height:110px;outline:none;transition:border-color 0.2s;}
.open-input:focus{border-color:var(--accent2);}
.submit-btn{width:100%;margin-top:0.75rem;padding:1rem;border-radius:12px;border:none;cursor:pointer;background:linear-gradient(135deg,var(--accent2),var(--accent));color:#fff;font-size:0.95rem;font-weight:700;font-family:'DM Sans',sans-serif;letter-spacing:1px;transition:all 0.2s;}
.submit-btn:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(75,139,232,0.3);}
.answer-reveal{margin-top:1.2rem;padding:1.2rem;border-radius:12px;background:rgba(75,232,122,0.05);border:1px solid rgba(75,232,122,0.2);display:none;}
.answer-reveal.show{display:block;}
.self-grade{display:none;margin-top:1rem;gap:0.75rem;}
.self-grade.show{display:flex;}
.grade-btn{flex:1;padding:0.9rem 0.5rem;border-radius:12px;border:2px solid;cursor:pointer;font-weight:700;font-size:0.85rem;font-family:'DM Sans',sans-serif;transition:all 0.2s;text-align:center;}
.grade-btn.bon{border-color:rgba(75,232,122,0.5);color:var(--green);background:rgba(75,232,122,0.08);}
.grade-btn.bon:hover{background:rgba(75,232,122,0.2);}
.grade-btn.partiel{border-color:rgba(232,184,75,0.5);color:var(--accent);background:rgba(232,184,75,0.08);}
.grade-btn.partiel:hover{background:rgba(232,184,75,0.2);}
.grade-btn.rate{border-color:rgba(232,75,75,0.5);color:var(--red);background:rgba(232,75,75,0.08);}
.grade-btn.rate:hover{background:rgba(232,75,75,0.2);}
.ai-analysis{margin-top:1rem;padding:1.2rem;border-radius:12px;background:rgba(75,139,232,0.05);border:1px solid rgba(75,139,232,0.2);}
.ai-loading{display:flex;align-items:center;gap:0.75rem;color:var(--accent2);font-size:0.9rem;}
.ai-dot{width:8px;height:8px;border-radius:50%;background:var(--accent2);animation:aiPulse 1.2s ease-in-out infinite;}
.ai-dot:nth-child(2){animation-delay:0.2s;}
.ai-dot:nth-child(3){animation-delay:0.4s;}
@keyframes aiPulse{0%,100%{opacity:0.3;transform:scale(0.8);}50%{opacity:1;transform:scale(1.2);}}
.next-btn{width:100%;margin-top:0.75rem;padding:1rem;border-radius:12px;border:1px solid var(--border);background:var(--surface2);color:var(--text);font-size:0.95rem;font-weight:600;cursor:pointer;transition:all 0.2s;display:none;}
.next-btn.show{display:block;}
.next-btn:hover{border-color:var(--accent);color:var(--accent);}

/* RESULT */
.result-screen{text-align:center;padding:2.5rem 0;}
.result-score{font-family:'Bebas Neue',sans-serif;font-size:5rem;color:var(--accent);letter-spacing:4px;}
.result-coins{font-family:'JetBrains Mono',monospace;font-size:1.3rem;color:var(--accent);margin:0.75rem 0;}
.btn-restart{padding:1rem 2.5rem;border-radius:12px;border:none;cursor:pointer;background:linear-gradient(135deg,var(--accent),#f0a030);color:#000;font-family:'Bebas Neue',sans-serif;font-size:1.2rem;letter-spacing:3px;transition:all 0.2s;margin-top:1rem;}
.btn-restart:hover{transform:translateY(-3px);box-shadow:0 10px 40px rgba(232,184,75,0.3);}

/* CAISSES */
.caisses-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1.2rem;margin-top:1rem;}
.caisse-card{background:var(--surface);border:2px solid var(--border);border-radius:22px;padding:1.8rem;text-align:center;cursor:pointer;transition:all 0.3s;position:relative;overflow:hidden;}
.caisse-card:hover:not(.cant-afford){transform:translateY(-5px);}
.caisse-car{border-color:var(--rare);}
.caisse-car:hover:not(.cant-afford){box-shadow:0 20px 60px rgba(75,139,232,0.2);}
.caisse-rallye{border-color:var(--green);}
.caisse-rallye:hover:not(.cant-afford){box-shadow:0 20px 60px rgba(75,232,122,0.2);}
.caisse-pilote{border-color:var(--epic);}
.caisse-pilote:hover:not(.cant-afford){box-shadow:0 20px 60px rgba(164,75,232,0.2);}
.caisse-circuit{border-color:#e87a4b;}
.caisse-circuit:hover:not(.cant-afford){box-shadow:0 20px 60px rgba(232,122,75,0.2);}
.caisse-circuit .caisse-name{color:#e87a4b;}
.caisse-legend{grid-column:1/-1;}
.caisse-legend{border-color:var(--legendary);}
.caisse-legend:hover:not(.cant-afford){box-shadow:0 20px 60px rgba(232,184,75,0.3);}
.caisse-icon{font-size:3rem;margin-bottom:0.75rem;display:block;}
.caisse-name{font-family:'Bebas Neue',sans-serif;font-size:1.5rem;letter-spacing:3px;margin-bottom:0.4rem;}
.caisse-car .caisse-name{color:var(--rare);}
.caisse-rallye .caisse-name{color:var(--green);}
.caisse-pilote .caisse-name{color:var(--epic);}
.caisse-legend .caisse-name{color:var(--legendary);}
.caisse-desc{color:var(--text-dim);font-size:0.8rem;margin-bottom:1.2rem;}
.caisse-price{display:inline-flex;align-items:center;gap:5px;background:rgba(232,184,75,0.1);border:1px solid rgba(232,184,75,0.3);padding:6px 16px;border-radius:20px;font-family:'JetBrains Mono',monospace;font-weight:700;color:var(--accent);font-size:0.9rem;}
.cant-afford{opacity:0.4;cursor:not-allowed;}

/* CASE OPENING */
.case-opening-overlay{position:fixed;inset:0;z-index:300;background:#000;display:flex;flex-direction:column;align-items:center;justify-content:center;opacity:0;pointer-events:none;transition:opacity 0.4s;}
.case-opening-overlay.show{opacity:1;pointer-events:all;}
.case-title{font-family:'Bebas Neue',sans-serif;font-size:1.8rem;letter-spacing:6px;color:var(--accent);margin-bottom:2.5rem;text-align:center;}
.case-reel-wrap{width:100%;max-width:820px;overflow:hidden;position:relative;}
.case-reel-wrap::before,.case-reel-wrap::after{content:'';position:absolute;top:0;bottom:0;width:180px;z-index:2;pointer-events:none;}
.case-reel-wrap::before{left:0;background:linear-gradient(90deg,#000,transparent);}
.case-reel-wrap::after{right:0;background:linear-gradient(-90deg,#000,transparent);}
.case-selector-line{position:absolute;top:0;bottom:0;left:50%;transform:translateX(-50%);width:3px;background:var(--accent);z-index:3;box-shadow:0 0 20px var(--accent);}
.case-reel{display:flex;gap:8px;padding:1rem 0;will-change:transform;}
.case-item{flex-shrink:0;width:130px;height:160px;border-radius:14px;border:2px solid var(--border);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;background:var(--surface);font-size:2.2rem;}
.case-item.common{border-color:var(--common);}
.case-item.rare{border-color:var(--rare);}
.case-item.epic{border-color:var(--epic);}
.case-item.legendary{border-color:var(--legendary);background:rgba(232,184,75,0.05);}
.case-item-name{font-size:0.58rem;text-align:center;padding:0 6px;color:var(--text-dim);font-weight:600;}
.case-item-rarity{font-size:0.52rem;text-transform:uppercase;letter-spacing:1px;font-weight:700;}
.case-item.common .case-item-rarity{color:var(--common);}
.case-item.rare .case-item-rarity{color:var(--rare);}
.case-item.epic .case-item-rarity{color:var(--epic);}
.case-item.legendary .case-item-rarity{color:var(--legendary);}

/* WIN */
.win-result{position:fixed;inset:0;z-index:400;background:rgba(0,0,0,0.95);display:flex;flex-direction:column;align-items:center;justify-content:center;opacity:0;pointer-events:none;transition:opacity 0.5s;backdrop-filter:blur(10px);}
.win-result.show{opacity:1;pointer-events:all;}
.win-card{text-align:center;max-width:380px;width:90%;animation:winPop 0.5s cubic-bezier(0.175,0.885,0.32,1.275) both;}
@keyframes winPop{from{transform:scale(0.5) translateY(40px);opacity:0;}to{transform:scale(1) translateY(0);opacity:1;}}
.win-emoji{font-size:5.5rem;display:block;margin-bottom:1rem;}
.win-name{font-family:'Bebas Neue',sans-serif;font-size:2.2rem;letter-spacing:4px;margin-bottom:0.4rem;}
.win-name.common{color:var(--common);}
.win-name.rare{color:var(--rare);}
.win-name.epic{color:var(--epic);}
.win-name.legendary{color:var(--legendary);}
.win-rarity{text-transform:uppercase;letter-spacing:3px;font-size:0.85rem;margin-bottom:1.8rem;}
.win-rarity.common{color:var(--common);}
.win-rarity.rare{color:var(--rare);}
.win-rarity.epic{color:var(--epic);}
.win-rarity.legendary{color:var(--legendary);}
.win-sparkle{position:absolute;inset:0;pointer-events:none;overflow:hidden;}
.sparkle{position:absolute;border-radius:50%;animation:sparkleAnim 1.5s ease-out forwards;}
@keyframes sparkleAnim{0%{transform:scale(0) translate(0,0);opacity:1;}100%{transform:scale(1) translate(var(--tx),var(--ty));opacity:0;}}
.win-close{padding:0.9rem 2.5rem;border-radius:12px;border:none;cursor:pointer;font-family:'Bebas Neue',sans-serif;font-size:1.2rem;letter-spacing:3px;transition:all 0.2s;}
.win-close.legendary{background:var(--legendary);color:#000;}
.win-close.epic{background:var(--epic);color:#fff;}
.win-close.rare{background:var(--rare);color:#fff;}
.win-close.common{background:var(--surface2);color:var(--text);border:1px solid var(--common);}

/* COLLECTION */
.collection-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(140px,1fr));gap:0.85rem;margin-top:0.75rem;}
.coll-item{background:var(--surface);border:2px solid var(--border);border-radius:14px;padding:1rem;text-align:center;transition:all 0.2s;}
.coll-item:hover{transform:translateY(-3px);}
.coll-item.common{border-color:rgba(154,154,170,0.4);}
.coll-item.rare{border-color:rgba(75,139,232,0.5);box-shadow:0 0 14px rgba(75,139,232,0.1);}
.coll-item.epic{border-color:rgba(164,75,232,0.5);box-shadow:0 0 14px rgba(164,75,232,0.1);}
.coll-item.legendary{border-color:rgba(232,184,75,0.6);box-shadow:0 0 18px rgba(232,184,75,0.15);}
.coll-emoji{font-size:2rem;display:block;margin-bottom:0.4rem;}
.coll-name{font-size:0.72rem;font-weight:600;margin-bottom:3px;line-height:1.3;}
.coll-rarity{font-size:0.62rem;text-transform:uppercase;letter-spacing:1px;}
.coll-rarity.common{color:var(--common);}
.coll-rarity.rare{color:var(--rare);}
.coll-rarity.epic{color:var(--epic);}
.coll-rarity.legendary{color:var(--legendary);}
.coll-count{font-family:'JetBrains Mono',monospace;font-size:0.65rem;color:var(--text-dim);margin-top:3px;}
.empty-collection{text-align:center;padding:3rem;color:var(--text-dim);grid-column:1/-1;}
.empty-collection span{font-size:2.5rem;display:block;margin-bottom:0.75rem;}
.filter-tabs{display:flex;gap:6px;margin-bottom:1.2rem;flex-wrap:wrap;}
.filter-tab{padding:5px 14px;border-radius:20px;border:1px solid var(--border);background:none;color:var(--text-dim);cursor:pointer;font-size:0.78rem;font-weight:600;transition:all 0.2s;}
.filter-tab:hover,.filter-tab.active{border-color:var(--accent);color:var(--accent);background:rgba(232,184,75,0.05);}

/* POKEDEX */
.pokedex-stats{display:flex;gap:0.75rem;margin-bottom:1.2rem;flex-wrap:wrap;}
.pokedex-stat{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:0.65rem 1rem;text-align:center;flex:1;min-width:80px;}
.pokedex-stat-num{font-family:'Bebas Neue',sans-serif;font-size:1.6rem;color:var(--accent);}
.pokedex-stat-label{font-size:0.65rem;text-transform:uppercase;letter-spacing:1px;color:var(--text-dim);}
.pokedex-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(120px,1fr));gap:0.75rem;}
.pdx-item{background:var(--surface);border:2px solid var(--border);border-radius:14px;padding:0.9rem;text-align:center;transition:all 0.2s;position:relative;}
.pdx-item:hover{transform:translateY(-3px);}
.pdx-item.locked{filter:grayscale(1);opacity:0.35;}
.pdx-item.locked .pdx-emoji{filter:brightness(0);}
.pdx-item.common{border-color:rgba(154,154,170,0.4);}
.pdx-item.rare{border-color:rgba(75,139,232,0.5);box-shadow:0 0 12px rgba(75,139,232,0.1);}
.pdx-item.epic{border-color:rgba(164,75,232,0.5);box-shadow:0 0 12px rgba(164,75,232,0.1);}
.pdx-item.legendary{border-color:rgba(232,184,75,0.6);box-shadow:0 0 16px rgba(232,184,75,0.15);}
.pdx-item.locked{border-color:var(--border) !important;box-shadow:none !important;}
.pdx-emoji{font-size:1.8rem;display:block;margin-bottom:0.4rem;}
.pdx-name{font-size:0.65rem;font-weight:600;margin-bottom:3px;line-height:1.3;}
.pdx-rarity{font-size:0.57rem;text-transform:uppercase;letter-spacing:1px;}
.pdx-rarity.common{color:var(--common);}
.pdx-rarity.rare{color:var(--rare);}
.pdx-rarity.epic{color:var(--epic);}
.pdx-rarity.legendary{color:var(--legendary);}

/* SELL */
.sell-btn{margin-top:5px;padding:4px 8px;border-radius:7px;border:1px solid rgba(232,184,75,0.3);background:rgba(232,184,75,0.08);color:var(--accent);font-size:0.68rem;font-weight:700;cursor:pointer;transition:all 0.2s;width:100%;}
.sell-btn:hover{background:rgba(232,184,75,0.2);border-color:var(--accent);}

/* MISC */
.screen-title{font-family:'Bebas Neue',sans-serif;font-size:2.2rem;letter-spacing:5px;color:var(--text);margin-bottom:0.4rem;}
.screen-title span{color:var(--accent);}
.screen-sub{color:var(--text-dim);margin-bottom:1.5rem;}
.back-btn{display:inline-flex;align-items:center;gap:6px;background:none;border:1px solid var(--border);color:var(--text-dim);padding:7px 14px;border-radius:9px;cursor:pointer;font-size:0.82rem;transition:all 0.2s;margin-bottom:1.2rem;}
.back-btn:hover{border-color:var(--accent);color:var(--accent);}

/* SUBJECT BADGE in quiz */
.subject-badge{display:inline-flex;align-items:center;gap:6px;font-family:'JetBrains Mono',monospace;font-size:0.7rem;padding:3px 10px;border-radius:20px;margin-bottom:0.5rem;}
.subject-badge.meca{background:rgba(75,139,232,0.15);color:var(--accent2);border:1px solid rgba(75,139,232,0.3);}
.subject-badge.thermo{background:rgba(232,122,75,0.15);color:#e87a4b;border:1px solid rgba(232,122,75,0.3);}
.subject-badge.pneu{background:rgba(63,214,200,0.15);color:var(--pneu);border:1px solid rgba(63,214,200,0.3);}

@media(max-width:600px){
  .mode-grid{grid-template-columns:1fr;}
  .caisses-grid,.subject-grid,.exam-grid{grid-template-columns:1fr;}
  .stats-bar{grid-template-columns:1fr;}
  .theme-grid{grid-template-columns:1fr;}
  nav{padding:0 0.75rem;}
  .nav-logo{font-size:1.1rem;letter-spacing:2px;}
  .nav-tab{padding:6px 10px;font-size:0.72rem;}
}

/* ANIMATIONS */
button:active,.mode-card:active,.theme-btn:active,.subject-card:active,.caisse-card:not(.cant-afford):active,.word-chip:active{transform:scale(0.96);}
.screen.active{animation:screenIn 0.3s ease;}
@keyframes screenIn{from{opacity:0;transform:translateY(10px);}to{opacity:1;transform:translateY(0);}}
.option-btn.correct{animation:okPop 0.4s ease;}
.option-btn.wrong,.wrong-fill{animation:koShake 0.35s ease;}
@keyframes okPop{50%{transform:scale(1.025);box-shadow:0 0 22px rgba(75,232,122,0.35);}}
@keyframes koShake{25%{transform:translateX(-7px);}75%{transform:translateX(7px);}}
.win-result.show .win-emoji{animation:emojiIn 0.7s cubic-bezier(0.175,0.885,0.32,1.4);}
@keyframes emojiIn{from{transform:scale(0) rotate(-25deg);}to{transform:scale(1) rotate(0);}}
.win-result::before{content:'';position:absolute;width:640px;height:640px;border-radius:50%;pointer-events:none;opacity:0;}
.win-result.r-rare::before{opacity:1;background:radial-gradient(circle,rgba(75,139,232,0.25),transparent 65%);}
.win-result.r-epic::before{opacity:1;background:radial-gradient(circle,rgba(164,75,232,0.35),transparent 65%);animation:halo 2s ease-in-out infinite;}
.win-result.r-legendary::before{opacity:1;background:repeating-conic-gradient(rgba(232,184,75,0.22) 0 10deg,transparent 10deg 30deg);-webkit-mask:radial-gradient(circle,#000 10%,transparent 68%);mask:radial-gradient(circle,#000 10%,transparent 68%);animation:spin 14s linear infinite;}
@keyframes halo{50%{transform:scale(1.15);}}
@keyframes spin{to{transform:rotate(360deg);}}
.sound-btn{background:none;border:1px solid var(--border);border-radius:30px;padding:5px 10px;cursor:pointer;font-size:0.95rem;}
@media(prefers-reduced-motion:reduce){.screen.active,.option-btn,.wrong-fill,.win-result::before,.win-emoji{animation:none !important;}}
</style>
</head>
<body>

<nav>
  <div class="nav-logo">⚙️ AUTOTECH</div>
  <div class="nav-tabs">
    <button class="nav-tab active" onclick="showScreen('home')">Accueil</button>
    <button class="nav-tab" onclick="showScreen('quiz')">Réviser</button>
    <button class="nav-tab" onclick="showScreen('caisses')">Caisses</button>
    <button class="nav-tab" onclick="showScreen('collection')">Collection</button>
  </div>
  <div class="nav-right">
    <button class="sound-btn" id="soundBtn" title="Activer / couper le son">🔊</button>
    <div class="nav-coins" id="navCoins">🪙 <span id="coinDisplay">0</span></div>
  </div>
</nav>

<div class="coin-toast" id="coinToast"></div>

<main>

<!-- HOME -->
<div class="screen active" id="screen-home">
  <div class="hero">
    <h1>AUTOTECH STUDY</h1>
    <p>Maîtrise l'automobile. Gagne des pièces. Ouvre des caisses.</p>
  </div>
  <div class="stats-bar">
    <div class="stat-card"><div class="stat-number" id="statAnswered">0</div><div class="stat-label">Réponses données</div></div>
    <div class="stat-card"><div class="stat-number" id="statCorrect">0</div><div class="stat-label">Bonnes réponses</div></div>
    <div class="stat-card"><div class="stat-number" id="statCollection">0</div><div class="stat-label">Cartes collectées</div></div>
  </div>
  <div class="subject-grid">
    <div class="subject-card meca" onclick="selectSubject('meca')">
      <span class="subject-icon">🔧</span>
      <div class="subject-title">Mécanique</div>
      <div class="subject-desc">Suspensions, essieux, transmissions intégrales et boîtes automatiques</div>
      <div class="subject-count">43 questions · 5 thèmes</div>
    </div>
    <div class="subject-card thermo" onclick="selectSubject('thermo')">
      <span class="subject-icon">🔥</span>
      <div class="subject-title">Thermodynamique</div>
      <div class="subject-desc">Combustions, cycles moteurs, indice d'octane et thermodynamique appliquée</div>
      <div class="subject-count">Questions théorie · 4 examens</div>
    </div>
    <div class="subject-card pneu" onclick="selectSubject('pneu')">
      <span class="subject-icon">⚙️</span>
      <div class="subject-title">Pneumatique</div>
      <div class="subject-desc">Logique combinatoire, technologie air comprimé et applications auto (freinage, dessicateur)</div>
      <div class="subject-count">29 questions · 3 thèmes</div>
    </div>
    <div class="subject-card legis" onclick="selectSubject('legis')">
        <span class="subject-icon">⚖️</span>
        <div class="subject-title">Législation</div>
        <div class="subject-desc">Contrat de travail, clauses, suspension et fin, CCT</div>
        <div class="subject-count">34 questions · 4 thèmes</div>
      </div>
      </div>
  <div class="save-bar">
    <button class="back-btn" onclick="exportSave()">💾 Exporter ma sauvegarde</button>
    <button class="back-btn" onclick="document.getElementById('importFile').click()">📂 Importer une sauvegarde</button>
    <input type="file" id="importFile" accept=".json,application/json" style="display:none;" onchange="importSave(this)">
  </div>
</div>

<!-- QUIZ -->
<div class="screen" id="screen-quiz">

  <!-- SUBJECT SELECT -->
  <div id="subjectSelectPane">
    <h2 class="screen-title">CHOISIR LA <span>MATIÈRE</span></h2>
    <p class="screen-sub">Quelle matière veux-tu réviser ?</p>
    <div class="subject-grid">
      <div class="subject-card meca" onclick="selectSubject('meca')">
        <span class="subject-icon">🔧</span>
        <div class="subject-title">Mécanique</div>
        <div class="subject-desc">Suspensions, essieux, transmissions, boîtes auto</div>
        <div class="subject-count">43 questions · 5 thèmes</div>
      </div>
      <div class="subject-card thermo" onclick="selectSubject('thermo')">
        <span class="subject-icon">🔥</span>
        <div class="subject-title">Thermodynamique</div>
        <div class="subject-desc">Théorie — tous examens confondus</div>
        <div class="subject-count">30 sous-questions · 4 examens</div>
      </div>
      <div class="subject-card pneu" onclick="selectSubject('pneu')">
        <span class="subject-icon">⚙️</span>
        <div class="subject-title">Pneumatique</div>
        <div class="subject-desc">Logique, technologie air comprimé, applications auto</div>
        <div class="subject-count">29 questions · 3 thèmes</div>
      </div>
    <div class="subject-card legis" onclick="selectSubject('legis')">
        <span class="subject-icon">⚖️</span>
        <div class="subject-title">Législation</div>
        <div class="subject-desc">Contrat de travail, clauses, fin du contrat, CCT</div>
        <div class="subject-count">34 questions · 4 thèmes</div>
      </div>
      </div>
  </div>

  <!-- MODE SELECT -->
  <div id="modeSelectPane" style="display:none;">
    <button class="back-btn" onclick="backToSubjectSelect()">← Matières</button>
    <div class="subject-badge" id="modePaneBadge"></div>
    <h2 class="screen-title">CHOISIR UN <span>MODE</span></h2>
    <div class="mode-grid" id="modeGrid"></div>
  </div>

  <!-- THÈME SELECT (Meca / Pneu) -->
  <div id="themeSelectPane" style="display:none;">
    <button class="back-btn" onclick="backToModeSelect()">← Mode</button>
    <div class="subject-badge meca" id="themePaneBadge">🔧 Mécanique</div>
    <h2 class="screen-title">CHOISIR UN <span>THÈME</span></h2>
    <p class="screen-sub" id="modeSubtitle"></p>
    <div class="difficulty-select">
      <h3>⏱ DIFFICULTÉ (Timer)</h3>
      <div class="diff-btns" id="themeDiffBtns">
        <button class="diff-btn easy" id="themeDiffEasy" onclick="setDiff('easy',this)">🟢 Facile 30s</button>
        <button class="diff-btn normal active" id="themeDiffNormal" onclick="setDiff('normal',this)">🟡 Normal 20s</button>
        <button class="diff-btn hard" id="themeDiffHard" onclick="setDiff('hard',this)">🔴 Difficile 15s</button>
        <button class="diff-btn" onclick="setDiff('none',this)">⛔ Sans</button>
      </div>
    </div>
    <div class="theme-grid" id="themeGrid"></div>
    <button class="start-selected-btn" id="startSelectedBtn" onclick="startSelectedThemes()">Sélectionne un thème</button>
    <button class="all-themes-btn" onclick="startQuizThemed('all')" style="margin-top:0.5rem;">🚀 Tous les thèmes</button>
  </div>

  <!-- EXAM SELECT (Thermo) -->
  <div id="examSelectPane" style="display:none;">
    <button class="back-btn" onclick="backToModeSelect()">← Mode</button>
    <div class="subject-badge thermo">🔥 Thermodynamique</div>
    <h2 class="screen-title">CHOISIR UN <span>EXAMEN</span></h2>
    <p class="screen-sub">Entraîne-toi sur un examen spécifique ou sur tous les examens</p>
    <div class="difficulty-select">
      <h3>⏱ DIFFICULTÉ (Timer)</h3>
      <div class="diff-btns">
        <button class="diff-btn easy" onclick="setDiff('easy',this)">🟢 Facile 60s</button>
        <button class="diff-btn normal active" onclick="setDiff('normal',this)">🟡 Normal 40s</button>
        <button class="diff-btn hard" onclick="setDiff('hard',this)">🔴 Difficile 25s</button>
        <button class="diff-btn" onclick="setDiff('none',this)">⛔ Sans</button>
      </div>
    </div>
    <div class="exam-grid" id="examGrid"></div>
    <button class="all-themes-btn" onclick="startQuizThermo('all')" style="margin-top:0.75rem;">🚀 Tous les examens mélangés</button>
  </div>

  <!-- QUIZ CONTENT -->
  <div id="quizContent" style="display:none;">
    <button class="back-btn" onclick="goBackToMenu()">← Menu</button>
    <div class="quiz-header">
      <div class="streak-badge" id="streakBadge"><span class="streak-fire" id="streakFire">🔥</span> x<span id="streakDisplay">1</span></div>
      <div class="progress-wrap">
        <div class="progress-label"><span id="qNum">1</span> / <span id="qTotal">1</span></div>
        <div class="progress-bar"><div class="progress-fill" id="progressFill" style="width:0%"></div></div>
      </div>
      <div class="timer-wrap">
        <div class="timer-circle hidden" id="timerCircle">--</div>
        <div class="nav-coins" style="font-size:0.8rem;padding:4px 10px;">🪙 <span id="quizCoins">0</span></div>
      </div>
    </div>

    <!-- FLASHCARD -->
    <div id="flashcardMode" style="display:none;">
      <div class="subject-badge" id="fcBadge"></div>
      <div class="flashcard" id="flashcard" onclick="revealFlashcard()">
        <div class="question-theme" id="fcTheme"></div>
        <div class="flashcard-q" id="fcQuestion"></div>
        <div class="flip-hint" id="fcHint">👆 Clique pour révéler la réponse</div>
        <div class="flashcard-a" id="fcAnswer"></div>
      </div>
      <div class="flashcard-actions" id="fcActions" style="display:none;">
        <button class="btn-wrong" onclick="flashcardGrade('rate')">❌ Je savais pas</button>
        <button class="btn-correct" id="fcPartialBtn" onclick="flashcardGrade('partiel')" style="display:none;flex:1;padding:0.9rem;border-radius:12px;border:1px solid rgba(232,184,75,0.4);background:rgba(232,184,75,0.12);color:var(--accent);font-size:0.95rem;font-weight:600;">⚡ À moitié</button>
        <button class="btn-correct" onclick="flashcardGrade('bon')">✅ Je savais</button>
      </div>
    </div>

    <!-- MCQ -->
    <div id="mcqMode" style="display:none;">
      <div class="question-card">
        <div class="subject-badge" id="mcqBadge"></div>
        <div class="question-theme" id="mcqTheme"></div>
        <div class="question-text" id="mcqQuestion"></div>
        <div class="options-grid" id="mcqOptions"></div>
      </div>
      <button class="next-btn" id="mcqNext" onclick="nextQuestion()">Suivant →</button>
    </div>

    <!-- FILL IN BLANK -->
    <div id="blankMode" style="display:none;">
      <div class="question-card">
        <div class="subject-badge" id="blankBadge"></div>
        <div class="question-theme" id="blankTheme"></div>
        <div class="blank-mode-tabs">
          <button class="blank-mode-tab active" id="blankTabChoix" onclick="setBlankMode('choix')">📋 Choix de mots</button>
          <button class="blank-mode-tab" id="blankTabSaisie" onclick="setBlankMode('saisie')">⌨️ Saisie libre</button>
        </div>
        <div id="blankQuestionArea"></div>
        <div id="blankWordBank" class="blank-word-choice"></div>
        <button class="submit-btn" id="blankSubmit" onclick="submitBlank()" style="margin-top:0.75rem;">Valider</button>
        <div class="answer-reveal" id="blankReveal">
          <h4 style="color:var(--green);margin-bottom:0.5rem;font-size:0.85rem;text-transform:uppercase;letter-spacing:1px;">✅ Réponse</h4>
          <p id="blankFullAnswer"></p>
        </div>
      </div>
      <button class="next-btn" id="blankNext" onclick="nextQuestion()">Suivant →</button>
    </div>

    <!-- OPEN -->
    <div id="openMode" style="display:none;">
      <div class="question-card">
        <div class="subject-badge" id="openBadge"></div>
        <div class="question-theme" id="openTheme"></div>
        <div class="question-text" id="openQuestion"></div>
        <textarea class="open-input" id="openInput" placeholder="Tape ta réponse ici..."></textarea>
        <button class="submit-btn" id="openSubmit" onclick="submitOpen()">Analyser ma réponse</button>
        <div class="ai-analysis" id="aiAnalysis" style="display:none;"></div>
        <div class="answer-reveal" id="openReveal">
          <h4 style="color:#4b8be8;margin-bottom:0.75rem;font-size:0.85rem;text-transform:uppercase;letter-spacing:1px;">📖 Correction du prof</h4>
          <p id="openAnswer" style="line-height:1.7;"></p>
        </div>
        <div class="self-grade" id="selfGrade">
          <button class="grade-btn bon" onclick="selfGrade('bon')">✅ Bon<br><span style="font-size:0.75rem;opacity:0.8;">+15 🪙</span></button>
          <button class="grade-btn partiel" onclick="selfGrade('partiel')">⚡ Partiel<br><span style="font-size:0.75rem;opacity:0.8;">+8 🪙</span></button>
          <button class="grade-btn rate" onclick="selfGrade('rate')">❌ Raté<br><span style="font-size:0.75rem;opacity:0.8;">+0 🪙</span></button>
        </div>
      </div>
      <button class="next-btn" id="openNext" onclick="nextQuestion()">Suivant →</button>
    </div>

    <!-- RESULT -->
    <div id="resultScreen" style="display:none;" class="result-screen">
      <div style="font-size:2.5rem;">🏁</div>
      <div class="result-score" id="resultScore"></div>
      <p id="resultMsg" style="color:var(--text-dim);font-size:1rem;margin-top:0.5rem;"></p>
      <div class="result-coins" id="resultCoins"></div>
      <button class="btn-restart" onclick="goBackToMenu()">← Retour au menu</button>
    </div>
  </div>
</div>

<!-- CAISSES -->
<div class="screen" id="screen-caisses">
  <h2 class="screen-title">OUVRIR UNE <span>CAISSE</span></h2>
  <p class="screen-sub">200 🪙 par caisse — <span id="coinsForCases">0</span> pièces disponibles</p>
  <div class="caisses-grid" id="caissesGrid"></div>
</div>

<!-- COLLECTION -->
<div class="screen" id="screen-collection">
  <h2 class="screen-title">MA <span>COLLECTION</span></h2>
  <p class="screen-sub" id="collectionCount">0 cartes collectées</p>
  <div class="filter-tabs" style="margin-bottom:1rem;">
    <button class="filter-tab active" onclick="setCollectionMode('collection',this)">🃏 Ma Collection</button>
    <button class="filter-tab" onclick="setCollectionMode('pokedex',this)">📖 Pokédex</button>
    <button class="filter-tab" onclick="setCollectionMode('sell',this)">💰 Vendre doubles</button>
  </div>
  <div id="collectionView">
    <div class="filter-tabs">
      <button class="filter-tab active" onclick="filterCollection('all',this)">Tout</button>
      <button class="filter-tab" onclick="filterCollection('f1',this)">🏎️ F1</button>
      <button class="filter-tab" onclick="filterCollection('rallye',this)">🚗 Rallye</button>
      <button class="filter-tab" onclick="filterCollection('endurance',this)">🏁 Endurance</button>
      <button class="filter-tab" onclick="filterCollection('circuits',this)">🛣️ Circuits</button>
      <button class="filter-tab" onclick="filterCollection('legendary',this)">🏆 Légendaires</button>
    </div>
    <div class="collection-grid" id="collectionGrid"></div>
  </div>
  <div id="pokedexView" style="display:none;">
    <div class="pokedex-stats" id="pokedexStats"></div>
    <div class="filter-tabs">
      <button class="filter-tab active" onclick="filterPokedex('all',this)">Tout</button>
      <button class="filter-tab" onclick="filterPokedex('f1',this)">🏎️ F1</button>
      <button class="filter-tab" onclick="filterPokedex('rallye',this)">🚗 Rallye</button>
      <button class="filter-tab" onclick="filterPokedex('endurance',this)">🏁 Endurance</button>
      <button class="filter-tab" onclick="filterPokedex('circuits',this)">🛣️ Circuits</button>
    </div>
    <div class="pokedex-grid" id="pokedexGrid"></div>
  </div>
  <div id="sellView" style="display:none;">
    <div style="background:rgba(232,184,75,0.05);border:1px solid rgba(232,184,75,0.2);border-radius:14px;padding:1rem;margin-bottom:1.2rem;font-size:0.82rem;color:var(--text-dim);line-height:1.7;">
      💡 Vends tes cartes en double pour récupérer des pièces.<br>
      ⚪ Commun → <b style="color:var(--accent)">20 🪙</b> &nbsp;|&nbsp;
      🔵 Rare → <b style="color:var(--rare)">50 🪙</b> &nbsp;|&nbsp;
      🟣 Épique → <b style="color:var(--epic)">150 🪙</b> &nbsp;|&nbsp;
      🟡 Légendaire → <b style="color:var(--legendary)">400 🪙</b>
    </div>
    <div class="collection-grid" id="sellGrid"></div>
  </div>
</div>

</main>

<!-- CASE OPENING -->
<div class="case-opening-overlay" id="caseOpening">
  <div class="case-title" id="caseOpenTitle">OUVERTURE DE CAISSE</div>
  <div class="case-reel-wrap">
    <div class="case-selector-line"></div>
    <div class="case-reel" id="caseReel"></div>
  </div>
</div>

<!-- WIN -->
<div class="win-result" id="winResult">
  <div class="win-sparkle" id="winSparkle"></div>
  <div class="win-card">
    <span class="win-emoji" id="winEmoji"></span>
    <div class="win-name" id="winName"></div>
    <div class="win-rarity" id="winRarity"></div>
    <button class="win-close" id="winClose" onclick="closeWin()">Continuer</button>
  </div>
</div>

<script>
// ===================== DATA : MÉCANIQUE =====================
const QUESTIONS_MECA = [
  {id:1,subject:'meca',theme:"Fixation des essieux",q:"Qu'est-ce qu'un essieu de Dion ?",a:"C'est un essieu rigide reliant les roues mais dont le pont moteur est séparé et lié à la caisse. Il conserve le parallélisme des roues d'un essieu rigide tout en réduisant considérablement les masses non suspendues.",wrong:["C'est un essieu indépendant où chaque roue est reliée à la caisse par des biellettes séparées, permettant un débattement totalement libre.","C'est un essieu rigide classique où le pont moteur est intégré à l'essieu, transmettant la motricité directement aux roues.","C'est un système de suspension à bras tiré, où l'essieu est guidé par un seul bras longitudinal articulé sur la caisse."]},
  {id:2,subject:'meca',theme:"Fixation des essieux",q:"Qu'est-ce que le pompage d'un essieu semi-rigide ?",a:"C'est un déplacement parasite avant-arrière de l'essieu lors de ses débattements verticaux, dû à la géométrie de son guidage longitudinal. Il peut perturber la direction et provoquer des braquages induits indésirables.",wrong:["C'est l'oscillation verticale de l'essieu lorsqu'il franchit un dos d'âne, provoquant une perte d'adhérence momentanée des deux roues.","C'est le phénomène de rebond de l'essieu après une forte compression, causé par un amortisseur sous-dimensionné pour la masse.","C'est la variation de carrossage des roues lors des débattements, due à la flexion des bras de suspension sous charge latérale."]},
  {id:3,subject:'meca',theme:"Fixation des essieux",q:"Quelle est la différence entre la suspension McPherson et la pseudo McPherson ?",a:"McPherson : le ressort hélicoïdal entoure l'amortisseur (coaxial), très compact, idéal pour l'essieu avant des tractions. Pseudo McPherson : le ressort est positionné séparément sur un bras inférieur, offrant plus de liberté de conception et d'intégration.",wrong:["McPherson utilise un ressort à lames transversal, tandis que la pseudo McPherson utilise un ressort hélicoïdal coaxial autour de l'amortisseur.","Les deux systèmes sont identiques mécaniquement, la différence étant uniquement le matériau des silentblocs utilisés aux points d'articulation.","McPherson est réservé à l'essieu arrière des propulsions, tandis que la pseudo McPherson équipe exclusivement l'essieu avant des tractions."]},
  {id:4,subject:'meca',theme:"Fixation des essieux",q:"Sur un essieu multibras, un braquage élastique passif TOE-IN sous charge provoque quoi ?",a:"Il crée un léger braquage des roues vers l'extérieur du virage, accentuant le sous-virage → comportement sécuritaire, neutre et prévisible. L'inverse (TOE-OUT) génère du survirage (voitures sportives).",wrong:["Il crée un braquage des roues vers l'intérieur du virage, favorisant le survirage et améliorant la réactivité en entrée de courbe.","Il provoque une variation de chasse positive qui alourdit la direction en ligne droite mais améliore le retour au centre après virage.","Il génère un carrossage négatif automatique sous charge qui augmente la surface de contact des pneus extérieurs en virage."]},
  {id:5,subject:'meca',theme:"Fixation des essieux",q:"Qu'est-ce qu'un déport au sol négatif ?",a:"L'axe de pivot coupe le sol à l'extérieur du centre du pneu. En cas de freinage dissymétrique, la force crée un moment qui braque vers le côté freiné → contre-braquage spontané correct → sécurité passive.",wrong:["L'axe de pivot coupe le sol à l'intérieur du centre du pneu, ce qui provoque un braquage vers l'extérieur en cas de freinage d'urgence.","Le centre de la roue se trouve en dessous du niveau de la chaussée, ce qui abaisse le centre de gravité et améliore la tenue de route.","L'axe de pivot et le centre du pneu sont confondus au sol, ce qui annule tout moment de direction lors des freinages asymétriques."]},
  {id:6,subject:'meca',theme:"Fixation des essieux",q:"Qu'est-ce que l'empattement d'un véhicule ?",a:"C'est la distance entre les axes de rotation des essieux AV et AR. Il influe sur la stabilité longitudinale, le rayon de braquage et la répartition des masses.",wrong:["C'est la distance entre les flancs extérieurs des pneumatiques d'un même essieu, déterminant la largeur de voie du véhicule.","C'est la hauteur du centre de gravité par rapport au sol, qui détermine la résistance au roulis en virage et la stabilité dynamique.","C'est la distance entre le pare-chocs avant et le pare-chocs arrière, représentant la longueur totale de la carrosserie du véhicule."]},
  {id:7,subject:'meca',theme:"Fixation des essieux",q:"Qu'est-ce qu'un essieu semi-rigide à profil T ?",a:"Il est souple en torsion (chaque roue peut débattre indépendamment) mais rigide en flexion latérale (maintien du parallélisme). La forme en T crée un CIR qui détermine les braquages induits et le comportement dynamique.",wrong:["Il est rigide en torsion comme un essieu rigide classique, mais son profil en T allège la structure tout en maintenant une rigidité maximale.","Il est souple en flexion latérale, permettant un léger déplacement des roues en virage pour réduire les forces transmises à la caisse.","Son profil en T sert uniquement à intégrer le système de freinage à l'intérieur de la traverse, sans influence sur le comportement dynamique."]},
  {id:8,subject:'meca',theme:"Fixation des essieux",q:"Qu'est-ce qu'un braquage induit élastique ?",a:"C'est une variation involontaire de l'angle de direction d'une roue sous effet des forces de freinage, traction ou charge latérale agissant sur les silentblocs et la géométrie de suspension. Il peut améliorer (sous-virage passif) ou dégrader la stabilité.",wrong:["C'est le braquage volontaire appliqué par le conducteur via le volant, amplifié par le servo-frein hydraulique de la direction assistée.","C'est la variation d'angle de braquage causée par l'usure des pneumatiques, qui modifie progressivement le comportement directionnel du véhicule.","C'est un système actif qui corrige automatiquement la trajectoire en braquant légèrement les roues arrière en sens inverse des roues avant."]},
  {id:9,subject:'meca',theme:"Les suspensions",q:"Quelle est la différence principale entre un amortisseur monotube et bitube ?",a:"Monotube : chambre d'azote séparée par piston flottant (20 à 30 bar), aucune cavitation, montage dans tous les sens, meilleur refroidissement. Bitube : chambre concentrique externe (2,5 à 8 bars), moins cher, plus robuste mécaniquement, tige toujours en haut.",wrong:["Monotube : deux chambres concentriques avec huile et gaz mélangés, moins cher. Bitube : chambre unique avec piston flottant à très haute pression.","Monotube : tige toujours en position haute obligatoire, moins cher. Bitube : montage possible dans tous les sens, pression d'azote très élevée.","Monotube : amortissement uniquement en compression. Bitube : amortissement en compression et en détente grâce à deux pistons distincts."]},
  {id:10,subject:'meca',theme:"Les suspensions",q:"Pourquoi les ressorts hélicoïdaux ne peuvent-ils pas guider seuls une roue ?",a:"Ils ne génèrent que des forces dans leur axe et sont incapables de transmettre des forces latérales.",wrong:["Ils sont trop mous pour maintenir l'alignement des roues sous les forces de freinage et d'accélération longitudinales.","Leur raideur progressivement variable rend le contrôle précis de la géométrie de suspension impossible en conditions dynamiques.","Ils se déforment en torsion sous les efforts latéraux, ce qui modifie imprévisiblement le carrossage et la chasse des roues."]},
  {id:11,subject:'meca',theme:"Les suspensions",q:"Que peut provoquer une fréquence de résonance de la suspension à 1 Hz ou moins / 1,5 Hz ou plus ?",a:"≤1 Hz peut provoquer des nausées. ≥1,5 Hz peut provoquer des lésions vertébrales. La fréquence doit être choisie selon le véhicule et son usage.",wrong:["≤1 Hz provoque des lésions vertébrales par vibrations trop rapides. ≥1,5 Hz provoque des nausées par oscillations lentes et amples.","≤1 Hz améliore le confort en absorbant les petites irrégularités. ≥1,5 Hz améliore la tenue de route en limitant le roulis de caisse.","≤1 Hz est la plage idéale pour tous les véhicules. ≥1,5 Hz est uniquement utilisé sur les véhicules sportifs de compétition."]},
  {id:12,subject:'meca',theme:"Les suspensions",q:"La barre stabilisatrice (anti-roulis) agit uniquement lors de ?",a:"Débattements opposés des 2 roues d'un même essieu (roulis). Elle ne s'oppose pas aux débattements parallèles. Avantage : durcir le roulis sans durcir la suspension verticale.",wrong:["Débattements parallèles des 2 roues (passage sur dos d'âne), ce qui raidit la suspension verticale tout en laissant libre le roulis de caisse.","Tout type de débattement des roues, qu'il soit symétrique ou opposé, ce qui raidit uniformément la suspension dans toutes les situations.","Freinages brusques uniquement, où elle transfère les forces de décélération vers l'essieu avant pour éviter le plongeon de caisse."]},
  {id:13,subject:'meca',theme:"Les suspensions",q:"Dans un système anti-roulis actif, comment l'inclinaison en virage est-elle corrigée ?",a:"Par des vérins hydrauliques double effet placés en diagonales sur les barres anti-roulis (1/essieu). Un se rétracte et l'autre s'étend → caisse ramenée à l'horizontale. La barre reste rigide en ligne droite (confort).",wrong:["Par des moteurs électriques intégrés aux amortisseurs qui ajustent la hauteur de chaque roue indépendamment selon les capteurs d'accélération latérale.","Par une pompe hydraulique qui modifie la pression dans les ressorts pneumatiques, augmentant la raideur du côté intérieur du virage.","Par des actionneurs électromagnétiques sur les silentblocs qui rigidifient sélectivement les points d'articulation sous charge latérale."]},
  {id:14,subject:'meca',theme:"Les suspensions",q:"Pourquoi un véhicule chargé a-t-il une fréquence propre de résonance plus basse qu'à vide ?",a:"La masse m augmente → f = 1/(2π) × √(k/m) → à raideur constante, f diminue.",wrong:["La charge comprime les ressorts → la raideur effective augmente → f = 1/(2π) × √(k/m) → f augmente donc la fréquence est plus haute.","La charge augmente le frottement dans les amortisseurs → le système est plus amorti → la fréquence de résonance disparaît progressivement.","La charge modifie le centre de gravité → le moment d'inertie augmente → la fréquence de roulis diminue mais pas la fréquence verticale."]},
  {id:15,subject:'meca',theme:"Les suspensions",q:"Comment les butées hydrauliques progressives se distinguent-elles des butées caoutchouc ?",a:"Elles regroupent 3 amortisseurs en 1 : amortisseur principal, butée compression et butée détente. Elles dissipent l'énergie cinétique en chaleur via des orifices calibrés, sans rebond.",wrong:["Elles utilisent un matériau élastomère plus dur que le caoutchouc standard, ce qui augmente la progressivité sans ajouter de fonction d'amortissement.","Elles sont remplies d'air comprimé qui se comprime progressivement, contrairement au caoutchouc qui se déforme de façon linéaire sous charge.","Elles sont thermostatées pour maintenir une raideur constante quelle que soit la température, contrairement au caoutchouc qui durcit par le froid."]},
  {id:16,subject:'meca',theme:"Les suspensions",q:"Comment fonctionne l'amortisseur FSD (Frequency Selective Damping) ?",a:"Il possède une soupape secondaire à flux parallèle. À haute fréquence (vibrations route) : soupape ouverte → amortisseur doux (confort). À basse fréquence (roulis, freinage) : soupape fermée → amortisseur ferme (tenue de route). Compromis sans électronique.",wrong:["Il utilise un capteur électronique de fréquence qui pilote une vanne proportionnelle pour ajuster la viscosité de l'huile en temps réel.","À haute fréquence : soupape fermée → amortisseur ferme. À basse fréquence : soupape ouverte → amortisseur doux. Système piloté électroniquement.","Il repose sur un fluide magnétorhéologique dont la viscosité est contrôlée par un champ magnétique variable selon la fréquence des sollicitations."]},
  {id:17,subject:'meca',theme:"Les suspensions",q:"Quelle est la principale fonction de la suspension ?",a:"Le confort des occupants (absorption des chocs), la sécurité (roues toujours en contact avec le sol pour transmettre freinage et accélération), et la tenue en virage (contrôler l'inclinaison de la caisse).",wrong:["Réduire la consommation de carburant en absorbant les vibrations du moteur et en maintenant une assiette aérodynamique constante à haute vitesse.","Protéger la carrosserie des impacts en absorbant les chocs avant qu'ils n'atteignent la structure de la caisse et les organes mécaniques.","Répartir uniformément le poids du véhicule sur les quatre roues pour optimiser l'usure des pneumatiques et réduire les coûts d'entretien."]},
  {id:18,subject:'meca',theme:"Les suspensions",q:"Quel est l'avantage d'un ressort hélicoïdal à pas variable par rapport à un ressort linéaire ?",a:"Au début souple à vide (confort), puis se raidit progressivement sous charge (tenue de route). Idéal pour les véhicules aux variations de charges importantes.",wrong:["Il est plus léger qu'un ressort linéaire équivalent, réduisant les masses non suspendues et améliorant la réactivité de la suspension aux irrégularités.","Sa raideur constante quelle que soit la charge garantit un comportement parfaitement prévisible et reproductible dans toutes les conditions de conduite.","Il permet d'éliminer la barre anti-roulis car sa raideur variable compense naturellement le transfert de masse latéral en virage."]},
  {id:19,subject:'meca',theme:"Les suspensions",q:"Qu'est-ce que le centre de roulis d'un essieu ?",a:"Un point fictif instantané autour duquel la caisse pivote lors d'un roulis. Sa hauteur dépend de la géométrie de l'essieu et influence fortement la stabilité en virage.",wrong:["C'est le point d'ancrage fixe des barres anti-roulis sur la caisse, autour duquel s'exerce le couple de rappel lors des débattements opposés.","C'est le centre géométrique de l'essieu, situé au milieu de l'entraxe des roues, qui sert de référence pour le réglage du parallélisme.","C'est le point d'application de la force centrifuge sur la caisse en virage, déterminant l'amplitude du transfert de charge latéral."]},
  {id:20,subject:'meca',theme:"Les suspensions",q:"Quel est le rôle des silentblocs dans un essieu ?",a:"Les manchons de caoutchouc-métal permettent de petits déplacements élastiques contrôlés aux points d'articulation. Ils absorbent les vibrations et bruits, et leur déformation maîtrisée génère des braquages élastiques passifs bénéfiques.",wrong:["Ce sont des roulements à billes lubrifiés à vie qui permettent la rotation des bras de suspension sans jeu ni usure sur toute la durée de vie.","Ce sont des coupelles en plastique dur qui guident les ressorts hélicoïdaux et évitent le contact métal-métal entre le ressort et son assise.","Ce sont des joints d'étanchéité en caoutchouc qui protègent les rotules et les cardans des projections d'eau, de sel et de poussière."]},
  {id:21,subject:'meca',theme:"Les suspensions",q:"Quel avantage offre le parallélogramme de Watt sur un essieu rigide ?",a:"Il utilise 2 biellettes latérales articulées sur un levier central fixé à l'essieu. Il assure le guidage latéral tout en permettant un mouvement vertical purement linéaire, sans déplacement latéral parasite.",wrong:["Il remplace la barre Panhard par un seul point d'articulation central qui autorise un léger déplacement latéral contrôlé pour améliorer le confort.","Il utilise 3 biellettes disposées en triangle pour guider l'essieu latéralement et longitudinalement avec une raideur réglable indépendamment.","Il est fixé en un seul point sur la caisse et permet un débattement vertical plus important qu'une barre Panhard pour les véhicules tout-terrain."]},
  {id:22,subject:'meca',theme:"Les suspensions",q:"Un essieu multibras (multi-link) se définit par ?",a:"Minimum 5 tirants permettant de contrôler indépendamment chaque degré de liberté (braquage, carrossage, chasse) sous tous les efforts de conduite. C'est la solution la plus sophistiquée pour les suspensions indépendantes hautes performances.",wrong:["Exactement 4 bras : 2 transversaux et 2 longitudinaux, ce qui suffit à contrôler le carrossage et le parallélisme sous tous les efforts.","Minimum 3 biellettes avec au moins un bras en aluminium forgé pour réduire les masses non suspendues sur les véhicules haute performance.","Un bras unique en forme de L qui guide simultanément les mouvements verticaux et latéraux de la roue grâce à sa géométrie spécifique."]},
  {id:23,subject:'meca',theme:"Les suspensions",q:"Que comprennent les masses non suspendues d'un véhicule ?",a:"Tout ce qui n'est pas porté par les ressorts et suspension : roues, pneus, freins, moyeu et bras. Plus elles sont légères, meilleure est l'adhérence et la tenue de route.",wrong:["La caisse, le moteur et la boîte de vitesses, qui sont directement posés sur le châssis sans isolation des vibrations routières.","Uniquement les pneumatiques et les jantes, car ce sont les seuls éléments en contact direct avec la route sans interposition de ressort.","Le moteur, la boîte et le différentiel, dont le poids agit directement sur les roues sans être filtré par les éléments de suspension."]},
  {id:24,subject:'meca',theme:"Transmission intégrale",q:"Pourquoi le différentiel Audi à denture frontale peut-il transférer jusqu'à 85% du couple à l'AR ?",a:"Effet mécanique intrinsèque (auto-bloquant passif). Les forces axiales générées par l'application du couple sur des satellites poussent les planétaires contre des embrayages multidisques. Plus le couple est grand, plus le blocage est fort.",wrong:["Un calculateur électronique mesure en permanence le glissement de chaque essieu et commande des électrovannes qui ajustent la pression sur les embrayages.","Un fluide visqueux dans le boîtier de différentiel transmet le couple proportionnellement à la différence de vitesse entre les deux arbres de sortie.","Des aimants permanents dans le différentiel créent une force d'attraction proportionnelle au régime moteur, bloquant progressivement les planétaires."]},
  {id:25,subject:'meca',theme:"Transmission intégrale",q:"Sur un 4RM avec boîte de transfert, à quoi sert principalement la position N ?",a:"En N, les arbres de la boîte de transfert sont totalement désaccouplés → le véhicule peut être remorqué sans endommager la boîte de vitesse ou les ponts tournant à vide sans lubrifiant. Essentiel pour le remorquage longue distance.",wrong:["En N, le couple est distribué à 50/50 entre les essieux AV et AR pour le franchissement en terrain glissant, sans multiplicateur de couple.","En N, les 4 roues sont bloquées mécaniquement ensemble pour maximiser la traction en franchissement extrême de type rock crawling.","En N, la boîte de transfert passe en mode économique en désaccouplant l'essieu AR pour réduire la consommation sur route ouverte."]},
  {id:26,subject:'meca',theme:"Transmission intégrale",q:"Sur un 4RM à moteur transversal, comment le couple est-il transmis à l'essieu AR ?",a:"Un arbre de transmission entraîne en permanence une pompe à huile dans le différentiel arrière. La différence de vitesse entre essieux génère une pression qui actionne l'embrayage multidisques. Une électrovanne RCO gère le couple transmis.",wrong:["Un arbre de Cardan central rigide relie la boîte de vitesses transversale au différentiel arrière avec un rapport fixe de 50% du couple.","Un coupleur visqueux placé entre les deux essieux transfère automatiquement le couple vers l'AR dès qu'un glissement de l'AV est détecté.","Un système de chaîne intérieure dans la boîte de vitesses renvoie le couple vers l'AR via une couronne dentée et un pignon de renvoi."]},
  {id:27,subject:'meca',theme:"Transmission intégrale",q:"En virage stabilisé avec sous-virage, quel essieu reçoit le plus de couple avec un système à blocage variable ?",a:"Le train AR, car c'est le plus lent donc il reçoit les efforts les plus importants.",wrong:["Le train AV, car les roues directrices ont besoin de plus de motricité pour maintenir la trajectoire souhaitée en situation de sous-virage.","Les deux essieux reçoivent exactement le même couple car le système à blocage variable maintient toujours une répartition 50/50 en virage.","Aucun des deux : le système réduit le couple total pour limiter le sous-virage, l'ESP prenant le relais pour corriger la trajectoire."]},
  {id:28,subject:'meca',theme:"Transmission intégrale",q:"La boîte de transfert pour franchissement possède typiquement un rapport court de ?",a:"Le rapport 4:1 qui démultiplie le couple pour du franchissement (vitesse constante ±0,8 km/h). Blocage du différentiel central + verrouillage électrique.",wrong:["Le rapport 2:1 qui double le couple disponible tout en maintenant une vitesse maximale de 30 km/h pour le franchissement en terrain difficile.","Le rapport 6:1 qui permet une démultiplication extrême pour l'escalade de rochers, avec une vitesse maximale théorique de 0,3 km/h.","Le rapport 3:1 qui offre un compromis entre démultiplication du couple et maintien d'une vitesse suffisante sur piste forestière accidentée."]},
  {id:29,subject:'meca',theme:"Transmission intégrale",q:"Que permet le différentiel à denture frontale (satellites cylindriques) d'Audi ?",a:"Une répartition asymétrique (40% AV et 60% AR) sans engrenage conique, avec blocage automatique par forces axiales.",wrong:["Une répartition symétrique fixe (50% AV et 50% AR) qui s'adapte automatiquement grâce aux satellites cylindriques à denture hélicoïdale.","Une répartition variable entre 100% AV et 100% AR commandée électroniquement, sans possibilité de blocage mécanique passif du différentiel.","Une répartition 60% AV et 40% AR avec un blocage manuel actionnable par le conducteur via un commutateur au tableau de bord."]},
  {id:30,subject:'meca',theme:"Transmission intégrale",q:"En cas de survirage, comment réagit le couplage ESP + 4RM ?",a:"Délestage de l'essieu AR par le 4RM et l'ESP freine la roue AR extérieure → le couple va sur la roue AR intérieure pour ramener le véhicule dans sa trajectoire, sans décélérer.",wrong:["L'ESP freine les 4 roues simultanément pour réduire la vitesse et le 4RM transfère 100% du couple à l'essieu AV pour stabiliser le véhicule.","Le 4RM transfère tout le couple vers l'AV et l'ESP freine la roue AV intérieure pour créer un couple de lacet qui contre le survirage.","L'ESP coupe l'injection sur plusieurs cylindres pour réduire le couple moteur et le 4RM bloque les différentiels pour rigidifier la transmission."]},
  {id:31,subject:'meca',theme:"Boîtes automatiques",q:"Pourquoi le convertisseur hydrodynamique permet-il au moteur de tourner au ralenti sans caler en rapport engagé ?",a:"Le couple transmis est proportionnel au carré du régime → quasi nul au ralenti moteur. Avantage majeur pour l'embrayage.",wrong:["Un embrayage multidisques à commande hydraulique désolidarise automatiquement le moteur de la transmission dès que le régime descend sous 800 tr/min.","Un convertisseur centrifugal ne transmet le couple qu'au-delà d'un régime seuil de 1200 tr/min, permettant au moteur de ralentir librement.","Un fluide magnétorhéologique dans le convertisseur voit sa viscosité chuter au ralenti, supprimant toute transmission de couple à basse vitesse."]},
  {id:32,subject:'meca',theme:"Boîtes automatiques",q:"Le shift-lock conditionne le passage de la position P à une autre position car ?",a:"La clé est en position contact et la pédale de frein est enfoncée → évite les départs intempestifs.",wrong:["Le moteur doit tourner au-dessus de 500 tr/min et le frein à main doit être serré → empêche les manœuvres avec le moteur froid.","La vitesse du véhicule doit être nulle et la ceinture de sécurité bouclée → système de sécurité active obligatoire sur les BVA récentes.","Le niveau d'huile de boîte doit être à température et la porte conducteur doit être fermée → protection contre les sorties accidentelles."]},
  {id:33,subject:'meca',theme:"Boîtes automatiques",q:"Au point de calage d'un convertisseur (turbine bloquée, moteur pleine charge), que se passe-t-il ?",a:"Toute la puissance moteur est convertie en chaleur. La turbine ne tourne pas, le couple de sortie est maximum mais la puissance transmise est nulle.",wrong:["Le rendement est maximum car tout le couple moteur est transmis à la turbine, la chaleur dégagée étant minimale grâce au fluide circulant.","La turbine tourne à la même vitesse que l'impulseur, le convertisseur agit comme un accouplement rigide avec un rendement de 100%.","Le couple de sortie est nul car la turbine bloquée empêche la circulation du fluide, et toute l'énergie est renvoyée vers le réacteur."]},
  {id:34,subject:'meca',theme:"Boîtes automatiques",q:"Le lock-up (embrayage de pontage) du convertisseur a pour but de ?",a:"Solidariser l'impulseur et la turbine pour éliminer le glissement hydraulique → rendement de 100%. L'amortisseur de torsion absorbe les irrégularités du couple moteur.",wrong:["Bloquer mécaniquement le réacteur pour empêcher son contre-rotation et ainsi amplifier le couple de sortie en phase de démarrage.","Déconnecter l'impulseur du moteur thermique pour permettre la récupération d'énergie en décélération vers la batterie hybride du véhicule.","Relier hydrauliquement l'impulseur et le stator pour augmenter l'amplification de couple jusqu'à 3,5 lors des démarrages en côte chargé."]},
  {id:35,subject:'meca',theme:"Boîtes automatiques",q:"Le kickdown dans une BVA provoque quoi ?",a:"Un rétrogradage forcé au rapport inférieur pour utiliser tout le potentiel moteur (couple).",wrong:["Un passage immédiat au rapport le plus court disponible, le 1er, pour maximiser l'accélération quelle que soit la vitesse du véhicule.","Un blocage du convertisseur en mode direct pour maximiser le rendement de transmission et obtenir une accélération optimale sans glissement.","Une augmentation automatique de la pression hydraulique dans les vérins d'embrayage pour accélérer les passages de rapport suivants."]},
  {id:36,subject:'meca',theme:"Boîtes automatiques",q:"Pourquoi une BVA à 7 rapports consomme-t-elle moins qu'une BVM à 5 rapports ?",a:"7 rapports permettent de maintenir le moteur dans sa plage de consommation optimale, le lock-up ferme le convertisseur en conduite stabilisée, et un programme de conduite sélectionne le rapport idéal selon la charge et la pente.",wrong:["La BVA à 7 rapports utilise une huile de boîte de viscosité ultra-faible qui réduit les pertes par frottement de 40% par rapport à une boîte manuelle.","Les 7 pignons sont en acier allégé traité cémentation, réduisant l'inertie de rotation et les pertes mécaniques à haute vitesse de rotation.","La BVA à 7 rapports supprime le besoin de pompe à eau et d'alternateur séparés, ces auxiliaires étant intégrés directement dans la boîte."]},
  {id:37,subject:'meca',theme:"Boîtes automatiques",q:"Dans un train planétaire avec couronne (70 dents) et planétaire moteur (35 dents), quelle est la démultiplication ?",a:"(70+35)/35 = 3 → (Z couronne + Z planétaire) / Z planétaire = rapport de démultiplication.",wrong:["70/35 = 2 → le rapport est simplement le ratio entre le nombre de dents de la couronne et du planétaire moteur, soit 2:1.","(70-35)/35 = 1 → la démultiplication est calculée par la différence de dents divisée par le planétaire, donnant un rapport unitaire.","35/70 = 0,5 → le rapport de transmission est l'inverse du ratio couronne sur planétaire, correspondant à une surmultiplication de 0,5."]},
  {id:38,subject:'meca',theme:"Boîte DSG / Double embrayage",q:"Dans la DSG 7 rapports VAG, les rapports 1, 3, 5 et 7 sont transmis par ?",a:"L'arbre primaire 1 (intérieur).",wrong:["L'arbre secondaire 2 (extérieur) qui gère tous les rapports impairs via un train d'engrenages dédié à faible inertie.","L'arbre de sortie commun aux deux embrayages, qui reçoit alternativement le couple de E1 et E2 selon le rapport engagé.","Le pont différentiel avant, directement relié à l'embrayage E2 qui gère les rapports impairs sur ce modèle spécifique VAG."]},
  {id:39,subject:'meca',theme:"Boîte DSG / Double embrayage",q:"Quel est le principal inconvénient d'une boîte à double embrayage ?",a:"L'impossibilité de sauter d'un rapport pair à un autre rapport pair (ou impair à impair) sous charge. Seul le passage pair à impair ou impair à pair est possible sans interruption de couple. Bruit de craquement aux passages inattendus.",wrong:["La chaleur excessive générée lors des manœuvres lentes en trafic urbain, car les deux embrayages glissent simultanément pendant les phases de rampage.","L'impossibilité de rétrograder plus d'un rapport à la fois, limitant la disponibilité du couple moteur lors des dépassements d'urgence.","Le poids très élevé par rapport à une BVM équivalente, dû à la présence de deux embrayages complets et de deux arbres primaires parallèles."]},
  {id:40,subject:'meca',theme:"Boîte DSG / Double embrayage",q:"Qu'est-ce que la mécatronique d'une DSG 7 VAG ?",a:"L'unité centrale combinant calculateur électrique + distributeur électrohydraulique en un seul bloc compact et étanche. Elle gère la pression, les engagements, adaptations d'usure des embrayages et communique avec le calculateur moteur.",wrong:["C'est le nom du fluide spécial utilisé dans la DSG7 à sec, qui lubrifie les engrenages sans entrer en contact avec les embrayages à sec.","C'est le système de capteurs optiques qui mesure l'usure des embrayages et déclenche automatiquement leur remplacement à intervalles fixes.","C'est l'interface homme-machine du levier de vitesses, comprenant les commandes séquentielles au volant et l'affichage du rapport engagé."]},
  {id:41,subject:'meca',theme:"Boîte DSG / Double embrayage",q:"Quel est le principe fondamental de la boîte à double embrayage ?",a:"E1 = rapports impairs (1,3,5,7), E2 = rapports pairs (2,4,6) + marche AR. Pendant la conduite en 3ème (E1 fermée), la 4ème est déjà présélectionnée sur E2. Le passage se fait en instantané, sans interruption de couple.",wrong:["E1 gère la 1ère et la 2ème, E2 gère les rapports 3 à 7. La présélection porte toujours sur le rapport 2 rangs au-dessus du rapport engagé.","E1 et E2 sont tous deux fermés simultanément pendant les passages de rapport, créant une phase de chevauchement pour un transfert de couple progressif.","E1 gère les rapports pairs et E2 les impairs. Pendant la conduite en 4ème (E1), la 3ème est présélectionnée sur E2 pour les rétrogradages rapides."]},
  {id:42,subject:'meca',theme:"Boîte DSG / Double embrayage",q:"Pourquoi la DSG 7 VAG utilise-t-elle des embrayages à sec ?",a:"Pas de pertes par cisaillement de l'huile → meilleur rendement à faible charge (économie de carburant). Mais moins de capacité thermique → surchauffe possible en trafic intense ou conduite sportive répétée.",wrong:["Les embrayages à sec sont plus lourds et plus robustes que les embrayages à bain d'huile, ce qui augmente la durabilité sur les véhicules à forte puissance.","Les embrayages à sec permettent des passages de rapport plus rapides car l'absence d'huile réduit la résistance visqueuse lors du desserrage.","Les embrayages à sec fonctionnent à des températures plus élevées sans dégradation, ce qui les rend plus adaptés à la conduite sportive intense."]},
  {id:43,subject:'meca',theme:"Boîte DSG / Double embrayage",q:"Comment le moteur DC brushless de la mécatronique DSG 7 est-il différent du moteur DC classique ?",a:"Son rotor en aimants permanents (6 paires) et son stator d'électroaimants (6 paires). Communication par le calculateur mécatronique → pas d'usure, vitesses élevées possibles, fiabilité accrue.",wrong:["Il utilise des balais en carbone traité qui réduisent l'usure de 90% par rapport aux balais classiques, permettant 500 000 km sans remplacement.","Son rotor est bobiné avec un fil de cuivre de 99,99% de pureté qui réduit la résistance électrique et améliore le rendement de 15%.","Il fonctionne en courant alternatif triphasé converti en interne, ce qui lui permet d'être alimenté directement par le secteur lors du diagnostic."]},
];

// ===================== DATA : THERMODYNAMIQUE =====================
const QUESTIONS_THERMO = [
  // ============ JUIN 2020 ============

  // Q1 : 3 types → découpé en 4 sous-questions
  {id:101,subject:'thermo',exam:'juin2020',examLabel:'Juin 2020',theme:"Combustions anormales",
   q:"Quelle est la caractéristique COMMUNE aux 3 types de combustion anormale ?",
   a:"Toutes sont des combustions non contrôlées, différentes de la combustion normale.",
   profCorrection:"Caractéristique commune aux 3 : toutes sont des combustions non contrôlées, différentes de la combustion normale.",
   wrong:["Elles produisent toutes un bruit métallique caractéristique","Elles surviennent toutes avant l'étincelle de la bougie","Elles sont toutes causées par un carburant à faible indice d'octane"],
   blanks:[{text:"Les 3 combustions anormales sont toutes des combustions non ___, différentes de la combustion ___.",words:["contrôlées","normale","complètes","incomplètes","lentes"],answers:["contrôlées","normale"]}]},

  {id:102,subject:'thermo',exam:'juin2020',examLabel:'Juin 2020',theme:"Combustions anormales — Cliquetis",
   q:"Qu'est-ce que le cliquetis ? Donnez sa caractéristique particularisante.",
   a:"Auto-inflammation du gaz frais avant que le front de flamme normal l'atteigne. Se produit PENDANT la combustion normale. Cause un bruit métallique (détonation).",
   profCorrection:"Cliquetis : auto-inflammation du mélange avant que le front de flamme normal l'atteigne, causant un bruit métallique (détonation). Il survient PENDANT la combustion normale, simultanément au front de flamme.",
   wrong:["Inflammation du mélange AVANT l'étincelle, causée par un point chaud dans la chambre de combustion","Combustion qui se poursuit après la coupure du moteur, causée par des points chauds résiduels","Retard d'inflammation causant une montée en pression trop tardive dans le cycle"],
   blanks:[{text:"Le cliquetis = auto-inflammation du gaz ___ avant le front de flamme, causant un bruit ___.",words:["frais","métallique","brûlé","sourd","chaud"],answers:["frais","métallique"]}]},

  {id:103,subject:'thermo',exam:'juin2020',examLabel:'Juin 2020',theme:"Combustions anormales — Pré-allumage",
   q:"Qu'est-ce que le pré-allumage ? Donnez sa caractéristique particularisante.",
   a:"Inflammation du mélange AVANT l'étincelle de la bougie, causée par un point chaud dans la chambre de combustion. Provoque une montée en pression trop précoce.",
   profCorrection:"Pré-allumage (allumage retardé) : inflammation du mélange AVANT l'étincelle de la bougie, causée par un point chaud dans la chambre de combustion. Provoque une montée en pression trop précoce.",
   wrong:["Auto-inflammation du gaz frais pendant la combustion normale, causant un bruit métallique","Combustion qui se poursuit après la coupure du moteur, causée par des points chauds résiduels","Combustion incomplète laissant des hydrocarbures imbrûlés dans les gaz d'échappement"],
   blanks:[{text:"Le pré-allumage = inflammation AVANT l'___, causée par un ___ dans la chambre de combustion.",words:["étincelle","point chaud","détente","point froid","combustion"],answers:["étincelle","point chaud"]}]},

  {id:104,subject:'thermo',exam:'juin2020',examLabel:'Juin 2020',theme:"Combustions anormales — Ré-allumage",
   q:"Qu'est-ce que le ré-allumage (allumage spontané) ? Donnez sa caractéristique particularisante.",
   a:"Combustion qui se poursuit après la coupure du moteur, causée par des points chauds résiduels.",
   profCorrection:"Allumage spontané (ré-allumage) : combustion qui se poursuit après la coupure du moteur, causée par des points chauds résiduels.",
   wrong:["Auto-inflammation du gaz frais pendant la combustion, causant un bruit métallique","Inflammation avant l'étincelle, causée par un point chaud dans la chambre de combustion","Combustion incomplète due à un mélange trop riche en carburant"],
   blanks:[{text:"Le ré-allumage = combustion qui se poursuit ___ la coupure du moteur, causée par des ___ résiduels.",words:["après","points chauds","avant","dépôts froids","pendant"],answers:["après","points chauds"]}]},

  // Q2 : indice d'octane
  {id:105,subject:'thermo',exam:'juin2020',examLabel:'Juin 2020',theme:"Indice d'octane",
   q:"Pourquoi utilise-t-on préférentiellement des carburants à haut indice d'octane ?",
   a:"Car ils résistent mieux à l'auto-inflammation → moins de risque de cliquetis → meilleur rendement et performances accrues.",
   profCorrection:"Car il résiste mieux à l'auto-inflammation, donc moins de risque de cliquetis.\nMeilleur rendement et performances accrues.",
   wrong:["Car ils ont un pouvoir calorifique plus élevé que les carburants ordinaires","Car ils brûlent plus lentement et permettent un meilleur remplissage du cylindre","Car ils produisent moins de CO₂ lors de la combustion complète"],
   blanks:[{text:"Haut IO → résiste mieux à l'___ → moins de risque de ___ → meilleur rendement.",words:["auto-inflammation","cliquetis","pré-allumage","ré-allumage","combustion"],answers:["auto-inflammation","cliquetis"]}]},

  // Q3 : cycle réel — découpé en sous-questions par cause
  {id:106,subject:'thermo',exam:'juin2020',examLabel:'Juin 2020',theme:"Cycle réel — Non-instantanéité",
   q:"Quelle est la première cause de divergence entre cycle réel et cycle théorique ? (pertes S1–S2)",
   a:"Les pertes par non-instantanéité de la combustion (S1–S2) : la combustion n'est pas instantanée, elle prend du temps.",
   profCorrection:"Les pertes par non-instantanéité de la combustion (S1–S2) : la combustion n'est pas instantanée, elle prend du temps.",
   wrong:["L'ouverture prématurée de la soupape d'échappement (S5) avant le PMB","Les fuites de gaz par la segmentation, négligeables moteur chaud","Les pertes par frottements mécaniques ou aérodynamiques qui augmentent avec N"],
   blanks:[{text:"Les pertes S1–S2 = pertes par ___ de la combustion (elle n'est pas ___)",words:["non-instantanéité","instantanée","dissociation","complète","irréversibilité"],answers:["non-instantanéité","instantanée"]}]},

  {id:107,subject:'thermo',exam:'juin2020',examLabel:'Juin 2020',theme:"Cycle réel — Pertes thermiques",
   q:"Quelles sont les pertes thermiques aux parois dans le cycle réel ? (surfaces S2, S3, S4)",
   a:"Les pertes thermiques aux parois de la chambre de combustion pendant la combustion (S2+S3) et pendant la détente (S4).",
   profCorrection:"Les pertes thermiques aux parois de la chambre de combustion pendant la combustion (S2 + S3) et pendant la détente (S4).",
   wrong:["Les pertes par pompage auprès des soupapes (S6) lors de l'admission et l'échappement","Les fuites de gaz par la segmentation, négligeables quand le moteur est chaud","Les pertes par non-instantanéité de la combustion représentées par la surface S1–S2"],
   blanks:[{text:"Pertes thermiques : pendant la ___ (S2+S3) et pendant la ___ (S4).",words:["combustion","détente","compression","admission","échappement"],answers:["combustion","détente"]}]},

  {id:108,subject:'thermo',exam:'juin2020',examLabel:'Juin 2020',theme:"Cycle réel — Soupape & fuites",
   q:"Quelles sont les 3 dernières causes de divergence cycle réel / théorique ? (S5, S6 et frottements)",
   a:"• Ouverture prématurée de la soupape d'échappement (S5) avant le PMB → légère perte de travail\n• Fuites de gaz par la segmentation (négligeables moteur chaud / régime élevé)\n• Pertes par pompage aux soupapes (S6)\n• Pertes par frottements mécaniques ou aérodynamiques (augmentent avec N)",
   profCorrection:"• L'ouverture prématurée de la soupape d'échappement (S5) : elle s'ouvre avant le PMB pour faciliter la vidange, entraînant une légère perte de travail.\n• Les fuites de gaz par la segmentation (négligeables moteur chaud / régime élevé).\n• Les pertes par pompage auprès des soupapes (S6).\n• Les pertes par frottements mécaniques ou aérodynamiques (augmentent avec N).",
   wrong:["Uniquement les fuites de gaz et les pertes par frottements mécaniques","Seulement les pertes thermiques aux parois et la combustion incomplète","La dissociation moléculaire et l'expansion moléculaire lors de la combustion"],
   blanks:[{text:"L'ouverture ___ de la soupape d'échappement (S5) entraîne une perte de travail. Les pertes par frottements ___ quand N augmente.",words:["prématurée","augmentent","tardive","diminuent","simultanée"],answers:["prématurée","augmentent"]}]},

  // ============ JANVIER 2025 ============

  {id:109,subject:'thermo',exam:'jv2025',examLabel:'Janvier 2025',theme:"Indice d'octane",
   q:"Comment se détermine l'indice d'octane d'un carburant ? (2 pts)",
   a:"On compare l'inflammabilité du carburant à celle d'un mélange heptane + iso-octane sur un monocylindre normalisé. L'IO = pourcentage d'iso-octane dans le mélange donnant la même inflammabilité.",
   profCorrection:"On compare l'inflammabilité du carburant à celle d'un mélange heptane + iso-octane sur un monocylindre normalisé.\nL'indice d'octane du carburant correspond au pourcentage d'iso-octane dans le mélange qui donne la même inflammabilité.",
   wrong:["On mesure son pouvoir calorifique par combustion en bombe calorimétrique en laboratoire","On calcule son ratio carbone/hydrogène à partir de sa formule chimique","On le détermine par chromatographie gazeuse de ses composants principaux"],
   blanks:[{text:"IO = % d'___ dans un mélange avec de l'___ donnant la même ___.",words:["iso-octane","heptane","inflammabilité","viscosité","densité"],answers:["iso-octane","heptane","inflammabilité"]}]},

  // Q b : découpé en 2
  {id:110,subject:'thermo',exam:'jv2025',examLabel:'Janvier 2025',theme:"Gaz monoatomiques vs diatomiques",
   q:"Les gaz diatomiques ont des cv plus élevées que les monoatomiques. De combien environ ?",
   a:"Environ 67% plus élevées.",
   profCorrection:"Les gaz diatomiques ont des cv environ 67% plus élevées que les gaz monoatomiques.",
   wrong:["Environ 25% plus élevées","Environ 2 fois plus élevées (100%)","Environ 40% plus élevées"],
   blanks:[{text:"Les gaz diatomiques ont des cv environ ___% plus élevées que les monoatomiques.",words:["67","25","50","100","40"],answers:["67"]}]},

  {id:111,subject:'thermo',exam:'jv2025',examLabel:'Janvier 2025',theme:"Gaz monoatomiques vs diatomiques",
   q:"Pourquoi les gaz diatomiques ont-ils des cv plus élevées que les monoatomiques ?",
   a:"Car leurs molécules possèdent des degrés de liberté supplémentaires : en plus de la translation et rotation (comme les monoatomiques), elles ont aussi des mouvements d'oscillation (vibration). Ces degrés supplémentaires absorbent de l'énergie → cv plus élevée.",
   profCorrection:"Car leurs molécules possèdent des degrés de liberté supplémentaires : en plus de la translation et rotation (comme les monoatomiques), elles ont aussi des mouvements d'oscillation (vibration). Ces degrés de liberté supplémentaires absorbent de l'énergie, d'où une cv plus élevée.",
   wrong:["Car les molécules diatomiques sont plus lourdes et nécessitent plus d'énergie pour s'agiter thermiquement","Car les liaisons covalentes des molécules diatomiques stockent de l'énergie potentielle supplémentaire","Car les gaz diatomiques ont une masse molaire plus élevée qui augmente leur capacité calorifique"],
   blanks:[{text:"Les diatomiques ont des degrés de liberté ___ : translation + rotation + ___ (vibration).",words:["supplémentaires","oscillation","identiques","conduction","rayonnement"],answers:["supplémentaires","oscillation"]}]},

  // Q c : cycle réel Jv2025 — mêmes sous-questions que juin 2020 mais avec l'étiquette jv2025
  {id:112,subject:'thermo',exam:'jv2025',examLabel:'Janvier 2025',theme:"Cycle réel — Pompage & non-instantanéité",
   q:"Pour le moteur 4 temps essence : quelles sont les pertes S6 et S1–S2 dans le cycle réel ?",
   a:"• Pertes par pompage auprès des soupapes (S6) lors de l'admission et l'échappement\n• Non-instantanéité de la combustion (S1–S2) : combustion non instantanée",
   profCorrection:"• Les pertes par pompage auprès des soupapes (S6).\n• La non-instantanéité de la combustion (S1 – S2).",
   wrong:["Les fuites de gaz par segmentation (S6) et les pertes par frottements aérodynamiques (S1-S2)","Les pertes thermiques aux parois (S6) et l'ouverture prématurée de la soupape (S1-S2)","La dissociation moléculaire (S6) et l'expansion moléculaire (S1-S2)"],
   blanks:[{text:"S6 = pertes par ___ aux soupapes. S1–S2 = ___ de la combustion.",words:["pompage","non-instantanéité","frottement","dissociation","fuites"],answers:["pompage","non-instantanéité"]}]},

  {id:113,subject:'thermo',exam:'jv2025',examLabel:'Janvier 2025',theme:"Cycle réel — Fuites & frottements",
   q:"Pour le cycle réel : comment évoluent les fuites de gaz et les pertes par frottements avec N ?",
   a:"• Fuites de gaz (segmentation/soupape pas étanche) : diminuent quand N et la température augmentent\n• Pertes par frottements mécaniques ou aérodynamiques : augmentent quand N augmente",
   profCorrection:"• Les fuites de gaz car segmentation et/ou soupape pas bien étanche (ces pertes diminuent quand N et la température augmentent).\n• Les pertes par frottement mécanique ou aérodynamique (elles augmentent quand N augmente).",
   wrong:["Fuites de gaz : augmentent avec N. Pertes par frottements : diminuent avec N","Fuites de gaz : constantes quel que soit N. Pertes par frottements : constantes également","Fuites de gaz : disparaissent à chaud. Pertes par frottements : disparaissent à haute vitesse"],
   blanks:[{text:"Fuites de gaz ___ quand N↑. Pertes par frottements ___ quand N↑.",words:["diminuent","augmentent","restent stables","disparaissent"],answers:["diminuent","augmentent"]}]},

  // ============ AVRIL 2026 ============

  // Q1 Pré-allumage → 3 sous-questions
  {id:114,subject:'thermo',exam:'avril2026',examLabel:'Avril 2026 (Dispense)',theme:"Pré-allumage — Définition & causes",
   q:"Définissez le pré-allumage et citez ses causes.",
   a:"Définition : auto-inflammation des gaz frais (mélange air-essence) AVANT l'étincelle de la bougie.\n\nCauses :\n• Point chaud dans la chambre de combustion (bougie inadaptée, dépôts de suie, érosion soupapes...)\n• Le point chaud allume les gaz les + chauds et + comprimés (les + proches du point chaud)",
   profCorrection:"Définition : le pré-allumage = auto-inflammation des gaz frais (mélange air-essence) AVANT l'étincelle de la bougie.\n\nCauses :\n• Présence d'un point chaud dans la chambre de combustion (bougie inadaptée, dépôts de suie, érosion des soupapes, etc.).\n• Le point chaud allume les gaz qui sont les + chauds et les + comprimés (les + proches du point chaud).",
   wrong:["Auto-inflammation PENDANT la combustion, causée par un excès de richesse du mélange","Auto-inflammation APRÈS la coupure, causée par des dépôts de carbone sur les pistons","Inflammation retardée causée par une bougie trop froide ne créant pas d'étincelle correcte"],
   blanks:[{text:"Pré-allumage = auto-inflammation AVANT l'___, causée par un ___ dans la chambre.",words:["étincelle","point chaud","détente","point froid","allumage"],answers:["étincelle","point chaud"]}]},

  {id:115,subject:'thermo',exam:'avril2026',examLabel:'Avril 2026 (Dispense)',theme:"Pré-allumage — Conséquences",
   q:"Quelles sont les conséquences du pré-allumage ?",
   a:"• Augmentation de la pression et de la température → risque d'auto-inflammation accrue\n• Détérioration du piston (segments, joint de culasse, soupapes, film d'huile et parois)\n• Risque de fonte du piston ou casse moteur",
   profCorrection:"Conséquences :\n• Augmentation de la pression et de la température → risque d'auto-inflammation accrue.\n• Détérioration du piston (segments, joint de culasse, soupapes, film d'huile et parois).\n• Risque de fonte du piston ou casse moteur.",
   wrong:["Bruit métallique et légère perte de puissance sans conséquences mécaniques graves","Augmentation du rendement thermique due à l'allumage anticipé du mélange","Réduction de la consommation de carburant par optimisation du cycle"],
   blanks:[{text:"Pré-allumage → ↑ pression et ___ → risque de fonte du ___ ou casse moteur.",words:["température","piston","carburant","vitesse","couple"],answers:["température","piston"]}]},

  {id:116,subject:'thermo',exam:'avril2026',examLabel:'Avril 2026 (Dispense)',theme:"Pré-allumage — Remèdes",
   q:"Quels sont les remèdes contre le pré-allumage ?",
   a:"• Usage d'un carburant à indice d'octane élevé\n• Bougie mieux adaptée (indice thermique)\n• Réglages améliorés (richesse, avance à l'allumage automatique)",
   profCorrection:"Remèdes :\n• Usage d'un carburant à indice d'octane élevé.\n• Bougie mieux adaptée (indice thermique).\n• Réglages améliorés (richesse, avance à l'allumage automatique).",
   wrong:["Augmenter le taux de compression et enrichir le mélange en carburant","Retarder l'allumage au maximum et diminuer le taux de compression","Utiliser un carburant à faible indice d'octane et réduire la richesse"],
   blanks:[{text:"Remèdes : carburant à ___ élevé + bougie mieux ___ + réglages améliorés.",words:["indice d'octane","adaptée","indice de cétane","usée","bas"],answers:["indice d'octane","adaptée"]}]},

  // Q2 Otto → 2 sous-questions
  {id:117,subject:'thermo',exam:'avril2026',examLabel:'Avril 2026 (Dispense)',theme:"Cycle de Otto — 3 phénomènes négligés",
   q:"Le cycle de Otto néglige au moins 3 phénomènes. Lesquels ?",
   a:"1. La variation des cp et cv avec la température (Otto les considère constantes)\n2. La dissociation moléculaire\n3. L'expansion moléculaire",
   profCorrection:"Le cycle de Otto néglige 3 phénomènes :\n• La variation des cp et cv avec la température (Otto les considère constantes).\n• La dissociation moléculaire.\n• L'expansion moléculaire.",
   wrong:["Les fuites de gaz, les pertes par pompage et le cliquetis","La variation de pression, la condensation et les pertes thermiques aux parois","La combustion incomplète, la recirculation des gaz et les pertes par frottement"],
   blanks:[{text:"Otto néglige : variation des ___ avec T°, ___ moléculaire et expansion moléculaire.",words:["cp et cv","dissociation","pressions","association","températures"],answers:["cp et cv","dissociation"]}]},

  {id:118,subject:'thermo',exam:'avril2026',examLabel:'Avril 2026 (Dispense)',theme:"Cycle de Otto — 4 conséquences",
   q:"Quelles sont les 4 conséquences importantes des 3 négligences du cycle de Otto ?",
   a:"Ces 3 négligences empêchent la prise en compte de l'influence sur le fonctionnement du moteur de 4 paramètres importants :\n• La richesse du mélange\n• L'humidité de l'air\n• La recirculation des gaz d'échappement\n• La nature du carburant",
   profCorrection:"Ces 3 négligences empêchent la prise en compte de l'influence sur le fonctionnement du moteur de 4 paramètres importants :\n• La richesse du mélange.\n• L'humidité de l'air.\n• La recirculation des gaz d'échappement.\n• La nature du carburant.",
   wrong:["Le rendement, la puissance, le couple et la consommation spécifique du moteur","Le cliquetis, le pré-allumage, le ré-allumage et les fuites de gaz par segmentation","Les pertes par pompage, friction, thermiques et les fuites de gaz"],
   blanks:[{text:"4 paramètres ignorés : la ___ du mélange, l'___ de l'air, la recirculation des gaz et la nature du carburant.",words:["richesse","humidité","pression","température","densité"],answers:["richesse","humidité"]}]},

  // Q3 Forces → 2 sous-questions
  {id:119,subject:'thermo',exam:'avril2026',examLabel:'Avril 2026 (Dispense)',theme:"Forces moléculaires — Van Der Waals",
   q:"Quelles sont les caractéristiques des forces de Van Der Waals ?",
   a:"Forces de Van Der Waals : attractives, dont l'intensité varie en fonction de d⁻⁷ (d = interdistance entre 2 molécules).",
   profCorrection:"Forces de Van Der Waals : attractives, dont l'intensité varie en fonction de d⁻⁷ (d = interdistance entre 2 molécules).",
   wrong:["Répulsives, dont l'intensité varie en fonction de d⁻¹³","Attractives, dont l'intensité varie en fonction de d⁻¹³","Répulsives, dont l'intensité varie en fonction de d⁻⁷"],
   blanks:[{text:"Van Der Waals : ___, intensité ∝ d⁻___.",words:["attractives","7","répulsives","13","nulles"],answers:["attractives","7"]}]},

  {id:120,subject:'thermo',exam:'avril2026',examLabel:'Avril 2026 (Dispense)',theme:"Forces moléculaires — Pauli",
   q:"Quelles sont les caractéristiques des forces de Pauli ?",
   a:"Forces de Pauli : répulsives, dont l'intensité varie en fonction de d⁻¹³ (d = interdistance entre 2 molécules).",
   profCorrection:"Forces de Pauli : répulsives, dont l'intensité varie en fonction de d⁻¹³.",
   wrong:["Attractives, dont l'intensité varie en fonction de d⁻⁷","Répulsives, dont l'intensité varie en fonction de d⁻⁷","Attractives, dont l'intensité varie en fonction de d⁻¹³"],
   blanks:[{text:"Pauli : ___, intensité ∝ d⁻___.",words:["répulsives","13","attractives","7","nulles"],answers:["répulsives","13"]}]},

  // ============ JANVIER 2026 (mêmes questions qu'avril 2026) ============

  {id:121,subject:'thermo',exam:'jv2026',examLabel:'Janvier 2026',theme:"Pré-allumage — Définition & causes",
   q:"Définissez le pré-allumage et citez ses causes.",
   a:"Définition : auto-inflammation des gaz frais AVANT l'étincelle de la bougie.\n\nCauses :\n• Point chaud dans la chambre de combustion (bougie inadaptée, dépôts de suie, érosion soupapes)\n• Le point chaud allume les gaz les + chauds et + comprimés",
   profCorrection:"Définition : le pré-allumage = auto-inflammation des gaz frais (mélange air-essence) AVANT l'étincelle de la bougie.\n\nCauses :\n• Présence d'un point chaud dans la chambre de combustion (bougie inadaptée, dépôts de suie, érosion des soupapes, etc.).\n• Le point chaud allume les gaz qui sont les + chauds et les + comprimés.",
   wrong:["Auto-inflammation PENDANT la combustion, causée par un excès de richesse du mélange","Auto-inflammation APRÈS la coupure, causée par des dépôts de carbone sur les pistons","Inflammation retardée causée par une bougie trop froide"],
   blanks:[{text:"Pré-allumage = auto-inflammation AVANT l'___, causée par un ___ dans la chambre.",words:["étincelle","point chaud","détente","point froid","allumage"],answers:["étincelle","point chaud"]}]},

  {id:122,subject:'thermo',exam:'jv2026',examLabel:'Janvier 2026',theme:"Pré-allumage — Conséquences",
   q:"Quelles sont les conséquences du pré-allumage ?",
   a:"• Augmentation de la pression et de la température → risque d'auto-inflammation accrue\n• Détérioration du piston (segments, joint de culasse, soupapes, film d'huile et parois)\n• Risque de fonte du piston ou casse moteur",
   profCorrection:"Conséquences :\n• Augmentation de la pression et de la température → risque d'auto-inflammation accrue.\n• Détérioration du piston (segments, joint de culasse, soupapes, film d'huile et parois).\n• Risque de fonte du piston ou casse moteur.",
   wrong:["Bruit métallique et légère perte de puissance sans conséquences mécaniques graves","Augmentation du rendement thermique due à l'allumage anticipé","Réduction de la consommation de carburant par optimisation du cycle"],
   blanks:[{text:"Pré-allumage → ↑ pression et ___ → risque de fonte du ___ ou casse moteur.",words:["température","piston","carburant","vitesse","couple"],answers:["température","piston"]}]},

  {id:123,subject:'thermo',exam:'jv2026',examLabel:'Janvier 2026',theme:"Pré-allumage — Remèdes",
   q:"Quels sont les remèdes contre le pré-allumage ?",
   a:"• Carburant à indice d'octane élevé\n• Bougie mieux adaptée (indice thermique)\n• Réglages améliorés (richesse, avance à l'allumage automatique)",
   profCorrection:"Remèdes :\n• Usage d'un carburant à indice d'octane élevé.\n• Bougie mieux adaptée (indice thermique).\n• Réglages améliorés (richesse, avance à l'allumage automatique).",
   wrong:["Augmenter le taux de compression et enrichir le mélange","Retarder l'allumage et diminuer le taux de compression","Utiliser un carburant à faible indice d'octane et fermer le papillon"],
   blanks:[{text:"Remèdes : carburant à ___ élevé + bougie mieux ___ + réglages améliorés.",words:["indice d'octane","adaptée","indice de cétane","usée","bas"],answers:["indice d'octane","adaptée"]}]},

  {id:124,subject:'thermo',exam:'jv2026',examLabel:'Janvier 2026',theme:"Cycle de Otto — 3 phénomènes négligés",
   q:"Le cycle de Otto néglige au moins 3 phénomènes. Lesquels ?",
   a:"1. La variation des cp et cv avec la température\n2. La dissociation moléculaire\n3. L'expansion moléculaire",
   profCorrection:"Le cycle de Otto néglige 3 phénomènes :\n• La variation des cp et cv avec la température (Otto les considère constantes).\n• La dissociation moléculaire.\n• L'expansion moléculaire.",
   wrong:["Les fuites de gaz, les pertes par pompage et le cliquetis","La variation de pression, la condensation et les pertes thermiques aux parois","La combustion incomplète, la recirculation des gaz et les pertes par frottement"],
   blanks:[{text:"Otto néglige : variation des ___ avec T°, ___ moléculaire et expansion moléculaire.",words:["cp et cv","dissociation","pressions","association","températures"],answers:["cp et cv","dissociation"]}]},

  {id:125,subject:'thermo',exam:'jv2026',examLabel:'Janvier 2026',theme:"Cycle de Otto — 4 conséquences",
   q:"Quelles sont les 4 conséquences importantes des 3 négligences du cycle de Otto ?",
   a:"4 paramètres dont l'influence est ignorée :\n• La richesse du mélange\n• L'humidité de l'air\n• La recirculation des gaz d'échappement\n• La nature du carburant",
   profCorrection:"Ces 3 négligences empêchent la prise en compte de l'influence sur le fonctionnement du moteur de 4 paramètres importants :\n• La richesse du mélange.\n• L'humidité de l'air.\n• La recirculation des gaz d'échappement.\n• La nature du carburant.",
   wrong:["Le rendement, la puissance, le couple et la consommation spécifique","Le cliquetis, le pré-allumage, le ré-allumage et les fuites de gaz","Les pertes par pompage, friction, thermiques et les fuites de gaz"],
   blanks:[{text:"4 paramètres ignorés : la ___ du mélange, l'___ de l'air, la recirculation des gaz et la nature du carburant.",words:["richesse","humidité","pression","température","densité"],answers:["richesse","humidité"]}]},

  {id:126,subject:'thermo',exam:'jv2026',examLabel:'Janvier 2026',theme:"Forces moléculaires — Van Der Waals",
   q:"Quelles sont les caractéristiques des forces de Van Der Waals ?",
   a:"Forces de Van Der Waals : attractives, intensité ∝ d⁻⁷ (d = interdistance entre 2 molécules).",
   profCorrection:"Forces de Van Der Waals : attractives, dont l'intensité varie en fonction de d⁻⁷ (d = interdistance entre 2 molécules).",
   wrong:["Répulsives, intensité ∝ d⁻¹³","Attractives, intensité ∝ d⁻¹³","Répulsives, intensité ∝ d⁻⁷"],
   blanks:[{text:"Van Der Waals : ___, intensité ∝ d⁻___.",words:["attractives","7","répulsives","13","nulles"],answers:["attractives","7"]}]},

  {id:127,subject:'thermo',exam:'jv2026',examLabel:'Janvier 2026',theme:"Forces moléculaires — Pauli",
   q:"Quelles sont les caractéristiques des forces de Pauli ?",
   a:"Forces de Pauli : répulsives, intensité ∝ d⁻¹³ (d = interdistance entre 2 molécules).",
   profCorrection:"Forces de Pauli : répulsives, dont l'intensité varie en fonction de d⁻¹³.",
   wrong:["Attractives, intensité ∝ d⁻⁷","Répulsives, intensité ∝ d⁻⁷","Attractives, intensité ∝ d⁻¹³"],
   blanks:[{text:"Pauli : ___, intensité ∝ d⁻___.",words:["répulsives","13","attractives","7","nulles"],answers:["répulsives","13"]}]},

  // ============ FAUX EXAM POUR ENTRAINEMENT LIBRE ============
  // Questions communes pour "tous les examens mélangés"
  {id:201,subject:'thermo',exam:'juin2020',examLabel:'Révision générale',theme:"Combustion normale",
   q:"Quelles sont les caractéristiques d'une combustion normale ?",
   a:"• Réaction chimique exothermique : CH + O₂ → CO + CO₂ + H₂O + NOX\n• Complète, sans CO ni suie\n• Bon rendement énergétique\n• Flamme stable avec peu ou pas de fumée",
   profCorrection:"Combustion normale :\n• Réaction chimique exothermique : CH + O₂ → CO + CO₂ + H₂O + NOX\n• Expansions moléculaires\n• Complète, sans CO ni suie\n• Bon rendement énergétique\n• Flamme stable avec peu ou pas de fumée",
   wrong:["Incomplète, produisant du CO et des suies avec un mauvais rendement","Explosive, produisant uniquement du CO₂ sans autres sous-produits","Lente et progressive, sans dégagement de chaleur notable"],
   blanks:[{text:"Combustion normale : ___, sans CO ni suie, bon rendement, flamme ___.",words:["complète","stable","incomplète","instable","lente"],answers:["complète","stable"]}]},

  {id:202,subject:'thermo',exam:'jv2025',examLabel:'Révision générale',theme:"Indice d'octane",
   q:"L'heptane a un IO = 0 et l'iso-octane IO = 100. Un carburant à 80% iso-octane et 20% heptane a quel IO ?",
   a:"IO = 80. Par définition, l'IO correspond au pourcentage d'iso-octane dans le mélange.",
   profCorrection:"Un carburant qui comporte 20% d'heptane et 80% d'iso-octane aura par définition un indice d'octane de 80.",
   wrong:["IO = 60 (moyenne pondérée des deux composants)","IO = 20 (correspondant au pourcentage d'heptane)","IO = 100 car la présence d'iso-octane est suffisante pour atteindre le maximum"],
   blanks:[{text:"80% iso-octane + 20% heptane → IO = ___.",words:["80","20","60","100","50"],answers:["80"]}]},

  {id:203,subject:'thermo',exam:'avril2026',examLabel:'Révision générale',theme:"Gaz parfait",
   q:"Sur quelle hypothèse principale repose le modèle du gaz parfait ?",
   a:"Les molécules sont sans interaction entre elles et leurs volumes propres sont négligeables. Valide à basse pression et température modérée.",
   profCorrection:"Le modèle du gaz parfait repose sur l'hypothèse que les molécules de gaz sont sans interaction entre elles et que leurs volumes propres sont négligeables. Cette hypothèse est réaliste à basse pression et température modérée.",
   wrong:["Les molécules ont toutes la même vitesse et la même énergie cinétique à tout instant","La pression est constante quelle que soit la température pour un volume donné","Les molécules rebondissent élastiquement sur les parois sans aucune perte d'énergie"],
   blanks:[{text:"Gaz parfait : molécules sans ___ entre elles et volumes ___ négligeables.",words:["interaction","propres","liaison","molaires","collision"],answers:["interaction","propres"]}]},

];

// ===================== DATA : PNEUMATIQUE =====================
const QUESTIONS_PNEU = [

  // ---------- THÈME 1 : LOGIQUE COMBINATOIRE ----------
  {id:301,subject:'pneu',theme:"Logique combinatoire",
   q:"Quelles sont les fonctions logiques de base à 1 entrée (OUI et NON) ?",
   a:"OUI (identité / recopie) : S = a, la sortie recopie l'entrée. NON (inverseur / complément) : S = ā, la sortie est l'inverse de l'entrée.",
   profCorrection:"OUI (identité) : S = a — la sortie vaut exactement l'entrée.\nNON (inverseur) : S = ā — la sortie est le complément de l'entrée (1→0, 0→1).",
   wrong:["OUI : S = ā (inverse l'entrée) · NON : S = a (recopie l'entrée)","OUI : S = a+1 (toujours vrai) · NON : S = a.0 (toujours faux)","OUI et NON sont identiques, les deux recopient simplement l'entrée a"],
   blanks:[{text:"La fonction OUI recopie l'entrée : S = ___. La fonction NON inverse l'entrée : S = ___.",words:["a","ā","1","0","a+b"],answers:["a","ā"]}]},

  {id:302,subject:'pneu',theme:"Logique combinatoire",
   q:"Différence entre la fonction ET (AND) et la fonction OU (OR) ?",
   a:"ET : S = a.b — la sortie vaut 1 seulement si TOUTES les entrées valent 1. OU : S = a+b — la sortie vaut 1 si AU MOINS UNE entrée vaut 1.",
   profCorrection:"Fonction ET (produit logique) : S = a.b. Sortie à 1 uniquement si toutes les entrées sont à 1.\nFonction OU (somme logique) : S = a+b. Sortie à 1 dès qu'au moins une entrée est à 1.",
   wrong:["ET : S à 1 si au moins une entrée à 1 · OU : S à 1 si toutes les entrées à 1","ET : S = a+b · OU : S = a.b (les notations sont inversées)","ET et OU donnent la même table de vérité, seule la notation change"],
   blanks:[{text:"ET : sortie à 1 si ___ les entrées sont à 1 (S = a.___ b). OU : sortie à 1 si ___ une entrée est à 1.",words:["toutes","au moins","point","aucune","plus"],answers:["toutes","point","au moins"]}]},

  {id:303,subject:'pneu',theme:"Logique combinatoire",
   q:"Qu'est-ce que la fonction OU exclusif (XOR) ?",
   a:"S = a⊕b = a.b̄ + ā.b. La sortie vaut 1 si les deux entrées sont DIFFÉRENTES, et 0 si elles sont identiques. C'est le détecteur de différence / d'inégalité.",
   profCorrection:"OU exclusif (XOR) : S = a⊕b = a.b̄ + ā.b.\nLa sortie est à 1 uniquement quand les entrées sont différentes (01 ou 10), et à 0 quand elles sont égales (00 ou 11).",
   wrong:["S = a.b : la sortie est à 1 quand les deux entrées sont identiques et à 1","S = a+b : la sortie est à 1 dès qu'au moins une entrée est à 1","Le OU exclusif est à 1 quand les deux entrées valent 1 simultanément"],
   blanks:[{text:"Le OU exclusif vaut 1 quand les entrées sont ___ : S = a.b̄ + ___.b. Il vaut 0 si elles sont ___.",words:["différentes","ā","identiques","égales","a"],answers:["différentes","ā","identiques"]}]},

  {id:304,subject:'pneu',theme:"Logique combinatoire",
   q:"Que sont les fonctions ET-NON (NAND) et OU-NON (NOR) ?",
   a:"ET-NON (NAND) : S = ¬(a.b) — c'est un ET suivi d'un inverseur. OU-NON (NOR) : S = ¬(a+b) — c'est un OU suivi d'un inverseur. Ce sont des fonctions universelles (on peut tout construire avec).",
   profCorrection:"ET-NON (NAND) : S = (a.b)‾ — sortie inverse de la fonction ET.\nOU-NON (NOR) : S = (a+b)‾ — sortie inverse de la fonction OU.\nCe sont des portes universelles : NAND ou NOR seuls suffisent à réaliser toute fonction logique.",
   wrong:["NAND : S = a.b (un simple ET) · NOR : S = a+b (un simple OU)","NAND : S = ā.b̄ · NOR : S = ā+b̄ (chaque entrée est inversée séparément)","NAND et NOR ne s'appliquent qu'à une seule entrée comme l'inverseur"],
   blanks:[{text:"Le ET-NON est un ET suivi d'un ___ : S = (a.b)‾. Le OU-NON est un ___ suivi d'un inverseur.",words:["inverseur","OU","ET","ressort","amplificateur"],answers:["inverseur","OU"]}]},

  {id:305,subject:'pneu',theme:"Logique combinatoire",
   q:"En quoi consiste la fonction INHIBITION ?",
   a:"S = a.b̄ : la sortie recopie l'entrée a, SAUF si l'entrée d'inhibition b est active (b=1), auquel cas la sortie est forcée à 0. b « interdit » le passage de a.",
   profCorrection:"Inhibition : S = a.b̄.\nLe signal a passe vers la sortie tant que l'entrée d'inhibition b est à 0. Dès que b = 1, la sortie est bloquée (forcée à 0), quelle que soit la valeur de a.",
   wrong:["S = a+b̄ : la sortie est à 1 sauf si a et b sont tous deux à 0","S = a.b : la sortie ne passe que si les deux entrées sont actives","L'inhibition force toujours la sortie à 1 quelle que soit l'entrée a"],
   blanks:[{text:"Inhibition : S = a.___ . Le signal a passe sauf si l'entrée d'inhibition b vaut ___, qui force la sortie à ___.",words:["b̄","1","0","ā","b"],answers:["b̄","1","0"]}]},

  {id:306,subject:'pneu',theme:"Logique combinatoire",
   q:"Énoncez les deux lois de De Morgan.",
   a:"Loi 1 : (a.b)‾ = ā + b̄ (le complément d'un produit = somme des compléments). Loi 2 : (a+b)‾ = ā.b̄ (le complément d'une somme = produit des compléments).",
   profCorrection:"De Morgan :\n• (a.b)‾ = ā + b̄ — la négation d'un ET devient un OU des négations.\n• (a+b)‾ = ā.b̄ — la négation d'un OU devient un ET des négations.\nEn pratique : on « casse la barre » et on change l'opérateur (. ↔ +).",
   wrong:["(a.b)‾ = ā.b̄ et (a+b)‾ = ā+b̄ (on inverse les variables sans changer l'opérateur)","(a.b)‾ = a+b et (a+b)‾ = a.b (on change juste l'opérateur sans inverser)","De Morgan ne s'applique qu'aux fonctions à une seule variable"],
   blanks:[{text:"De Morgan : (a.b)‾ = ā ___ b̄ et (a+b)‾ = ā ___ b̄. On casse la barre et on change l'___.",words:["+",".","opérateur","variable","=","ressort"],answers:["+",".","opérateur"]}]},

  {id:307,subject:'pneu',theme:"Logique combinatoire",
   q:"À quoi sert le tableau de Karnaugh et quelle est sa règle d'adjacence ?",
   a:"Il sert à simplifier graphiquement une fonction logique. Les cases sont disposées en code de Gray (un seul bit change entre deux cases voisines), ce qui rend adjacentes les cases différant d'une variable. On regroupe les 1 (ou les 0) en blocs de 2ⁿ cases (1, 2, 4, 8...) les plus grands possibles ; chaque groupe élimine les variables qui changent.",
   profCorrection:"Le tableau de Karnaugh simplifie une équation logique sans calcul algébrique lourd.\nLes lignes/colonnes suivent le code de Gray (un seul bit change à la fois) → les cases voisines ne diffèrent que d'une variable.\nOn regroupe les 1 (forme disjonctive) ou les 0 (forme conjonctive) en paquets de 2ⁿ cases, aussi grands que possible. Dans chaque groupe, les variables qui changent d'état disparaissent ; restent celles qui sont constantes.",
   wrong:["Le tableau de Karnaugh sert à mesurer la pression d'air dans un circuit pneumatique","Les cases suivent l'ordre binaire naturel (00,01,10,11) et on regroupe par 3 cases","Karnaugh sert à tracer la courbe de compression d'un gaz en fonction du volume"],
   blanks:[{text:"Karnaugh utilise le code de ___ (un seul ___ change entre cases voisines). On regroupe les 1 par paquets de ___ cases.",words:["Gray","bit","2ⁿ","Boole","3","octet"],answers:["Gray","bit","2ⁿ"]}]},

  {id:308,subject:'pneu',theme:"Logique combinatoire",
   q:"Différence entre forme canonique disjonctive et forme canonique conjonctive ?",
   a:"Disjonctive (somme de produits) : on regroupe les 1 du tableau → Y = somme de termes ET. Conjonctive (produit de sommes) : on regroupe les 0 → Y = produit de termes OU. La plus simple des deux est celle qui donne le moins de termes/variables.",
   profCorrection:"Forme disjonctive (somme de produits, SOP) : obtenue en regroupant les « 1 ». Résultat = OU de termes ET.\nForme conjonctive (produit de sommes, POS) : obtenue en regroupant les « 0 ». Résultat = ET de termes OU.\nOn retient la forme la plus simple (moins de portes/variables) pour le câblage.",
   wrong:["Disjonctive : on regroupe les 0 · Conjonctive : on regroupe les 1 (c'est l'inverse)","Disjonctive = produit de sommes · Conjonctive = somme de produits","Les deux formes donnent toujours strictement le même nombre de termes"],
   blanks:[{text:"La forme disjonctive regroupe les ___ (somme de produits). La forme conjonctive regroupe les ___ (produit de ___).",words:["1","0","sommes","produits","2"],answers:["1","0","sommes"]}]},

  {id:309,subject:'pneu',theme:"Logique combinatoire",examLabel:"Juin 2021 — Q1",
   q:"Examen Q1 — Karnaugh 4 variables. Mintermes : a.b.c̄.d̄ + a.b̄.c̄.d̄ + ā.b̄.c̄.d + a.b̄.c̄.d + a.b.c.d + a.b̄.c.d + a.b.c.d̄ + a.b̄.c.d̄ = 1. Donne la forme canonique disjonctive (regroupement des 1).",
   a:"Réponse-clé : Y = a + b̄.c̄.d  ⚠️ PIÈGE : cette forme n'est exacte QUE si le minterme a.b.c̄.d (1101) est aussi un 1 (9ᵉ minterme). Avec STRICTEMENT les 8 mintermes ci-dessus, « a » couvre aussi la case 1101 (qui vaut 0) → la forme exacte minimale est alors Y = a.d̄ + a.c + b̄.c̄.d. Erreur étudiant fréquente confondue ici : la copie « a.d̄ + b̄.c̄.d + a.c » est en réalité juste pour 8 mintermes.",
   profCorrection:"Cases à 1 : {1, 8, 9, 10, 11, 12, 14, 15} (a est le bit de poids fort, d le poids faible).\n\n▶ FORME DU CORRIGÉ : Y = a + b̄.c̄.d.\nElle suppose que la case 1101 (a.b.c̄.d, minterme 13) vaut aussi 1 — soit un 9ᵉ minterme, soit un « don't care ». Dans ce cas « a » couvre toute la moitié a=1 (8→15) + b̄.c̄.d couvre la case isolée 0001.\n\n▶ FORME EXACTE pour les 8 mintermes seuls : Y = a.d̄ + a.c + b̄.c̄.d.\nLe groupe « a » seul est interdit car la case 1101 (=0) y tomberait. On prend alors a.d̄ (8,10,12,14), a.c (10,11,14,15) et b̄.c̄.d (1,9).\n\n⚠️ La copie étudiant « a.d̄ + b̄.c̄.d + a.c » correspond donc à la forme exacte 8-mintermes (elle est juste), pas à une faute — la « faute » n'apparaît que si on attendait Y = a (avec la case 1101 sous-entendue à 1). Vérifie l'énoncé officiel pour savoir si la case 1101 est bien un minterme.",
   wrong:["Y = a.b + c.d : il suffit de regrouper les coins opposés du tableau","Y = ā + b.c.d̄ : on regroupe la moitié a=0 et la case restante","Y = b̄.c̄ + a.b : deux groupes de quatre cases suffisent toujours"],
   blanks:[{text:"Corrigé : Y = a + b̄.c̄.d (si la case 1101 vaut ___). Forme exacte 8 mintermes : Y = a.___ + a.c + b̄.c̄.d.",words:["1","d̄","0","b","d"],answers:["1","d̄"]}]},

  {id:310,subject:'pneu',theme:"Logique combinatoire",examLabel:"Juin 2021 — Q1d",
   q:"Examen Q1d — Entre la forme disjonctive et la forme conjonctive de ce Karnaugh, laquelle est la plus simple ?",
   a:"La forme canonique DISJONCTIVE est la plus simple (moins de termes et de variables que le produit de sommes obtenu à partir des 0 des colonnes ab=00 et 01). Réponse attendue : disjonctive.",
   profCorrection:"La forme disjonctive est la plus simple → réponse : DISJONCTIVE.\nLa conjonctive (produit de sommes construit à partir des 0 des colonnes ab=00 et ab=01) comporte davantage de facteurs, donc plus de portes au câblage.",
   wrong:["La conjonctive est la plus simple car elle n'utilise que des sommes","Les deux formes ont rigoureusement la même complexité, on choisit au hasard","La forme la plus simple est toujours la conjonctive en logique pneumatique"],
   blanks:[{text:"La forme la plus simple ici est la forme ___ (moins de termes que le ___ de sommes).",words:["disjonctive","produit","conjonctive","somme","double"],answers:["disjonctive","produit"]}]},

  {id:311,subject:'pneu',theme:"Logique combinatoire",examLabel:"Juin 2021 — Q2",
   q:"Examen Q2 — Simplifie mathématiquement : Y = a.b + a.b̄ + (a+b).(ā.b̄)‾",
   a:"Y = a + b. Étapes : (ā.b̄)‾ = a + b (De Morgan), donc (a+b).(a+b) = (a+b). On a alors Y = a.b + a.b̄ + (a+b) = a.(b+b̄) + a + b = a + a + b = a + b.",
   profCorrection:"Y = a.b + a.b̄ + (a+b).(ā.b̄)‾\n\n1) De Morgan : (ā.b̄)‾ = a + b.\n2) Donc (a+b).(a+b) = (a+b).\n3) Y = a.b + a.b̄ + (a+b).\n4) a.b + a.b̄ = a.(b+b̄) = a.\n5) Y = a + (a+b) = a + b.\n\nRésultat : Y = a + b → réalisé par une simple porte OU (≥1) avec entrées a et b.",
   wrong:["Y = a.b : seuls les termes communs aux deux entrées subsistent","Y = ā + b̄ : on applique De Morgan à l'ensemble de l'expression","Y = a.b + b : le terme (a+b) se simplifie en b uniquement"],
   blanks:[{text:"Par De Morgan (ā.b̄)‾ = ___ . Après simplification, Y = ___ , réalisée par une porte ___.",words:["a + b","a + b","OU","ET","a.b"],answers:["a + b","a + b","OU"]}]},

  {id:312,subject:'pneu',theme:"Logique combinatoire",
   q:"Quelles propriétés algébriques permettent de simplifier une équation logique ?",
   a:"Idempotence (a+a=a ; a.a=a), complémentarité (a+ā=1 ; a.ā=0), éléments neutres/absorbants (a+0=a, a.1=a, a+1=1, a.0=0), absorption (a+a.b=a ; a.(a+b)=a), distributivité, et De Morgan. On factorise puis on élimine les termes complémentaires.",
   profCorrection:"Propriétés clés :\n• Complémentarité : a+ā = 1 ; a.ā = 0.\n• Idempotence : a+a = a ; a.a = a.\n• Neutres/absorbants : a+0=a, a.1=a, a+1=1, a.0=0.\n• Absorption : a + a.b = a ; a.(a+b) = a.\n• Distributivité + De Morgan.\nLa méthode : factoriser (b+b̄)=1, repérer les termes complémentaires qui s'annulent, puis absorber.",
   wrong:["a+ā = 0 et a.ā = 1 (la complémentarité donne ces valeurs)","a+a = 2a et a.a = a² (les variables logiques se cumulent)","La distributivité n'existe pas en algèbre de Boole, seul De Morgan s'applique"],
   blanks:[{text:"Complémentarité : a + ā = ___ et a.ā = ___ . Absorption : a + a.b = ___ .",words:["1","0","a","b","ā"],answers:["1","0","a"]}]},

  // ---------- THÈME 2 : TECHNOLOGIE ----------
  {id:313,subject:'pneu',theme:"Technologie",
   q:"Pourquoi faut-il assécher l'air comprimé dans une installation pneumatique ?",
   a:"L'air aspiré contient de l'humidité. Comprimé puis refroidi, cet air se condense en eau dans les réservoirs, conduits et organes. L'eau provoque corrosion, gel, lessivage des lubrifiants et dysfonctionnements des vérins/distributeurs. On l'assèche pour fiabiliser le circuit.",
   profCorrection:"L'air atmosphérique contient de la vapeur d'eau. Lors de la compression puis du refroidissement, cette vapeur se condense (l'air froid retient moins d'humidité que l'air chaud).\nL'eau ainsi formée cause : corrosion, gel en hiver, entraînement/lessivage de l'huile, grippage des organes. D'où la nécessité de sécher l'air (sécheur/dessicateur, purgeurs).",
   wrong:["Pour augmenter la pression de service du circuit en supprimant l'air sec","Parce que l'eau améliore la lubrification mais refroidit trop les vérins","Pour rendre l'air plus dense et donc augmenter la force des vérins"],
   blanks:[{text:"L'air comprimé puis ___ condense son humidité en ___ , qui provoque corrosion et ___ .",words:["refroidi","eau","gel","chauffé","huile"],answers:["refroidi","eau","gel"]}]},

  {id:314,subject:'pneu',theme:"Technologie",
   q:"Énoncez la loi de Boyle-Mariotte.",
   a:"À température constante, le produit pression × volume d'une masse de gaz est constant : P.V = constante. Donc si on comprime (V diminue), la pression augmente proportionnellement.",
   profCorrection:"Loi de Boyle-Mariotte (transformation isotherme) : à température constante, P.V = constante, soit P₁.V₁ = P₂.V₂.\nQuand le volume diminue, la pression augmente dans le même rapport.",
   wrong:["À volume constant, P/T = constante : la pression suit la température","P.V = constante uniquement si la pression reste constante","Le produit P.T est constant quel que soit le volume du gaz"],
   blanks:[{text:"Boyle-Mariotte : à ___ constante, P.V = ___ . Si V diminue, P ___.",words:["température","constante","augmente","pression","diminue"],answers:["température","constante","augmente"]}]},

  {id:315,subject:'pneu',theme:"Technologie",
   q:"Énoncez la loi de Gay-Lussac (et Charles) pour les gaz.",
   a:"À volume constant, la pression est proportionnelle à la température absolue : P/T = constante (Gay-Lussac). À pression constante, le volume est proportionnel à la température : V/T = constante (Charles). Combinées avec Boyle : P.V/T = constante.",
   profCorrection:"• Gay-Lussac (V constant) : P/T = constante → la pression croît avec la température absolue (en kelvin).\n• Charles (P constante) : V/T = constante.\n• Loi combinée des gaz parfaits : P.V/T = constante (= n.R).",
   wrong:["À volume constant, P.T = constante : la pression baisse quand T monte","Le volume est inversement proportionnel à la température à pression constante","La température n'a aucune influence sur la pression d'un gaz enfermé"],
   blanks:[{text:"Gay-Lussac : à volume constant, P/T = ___ . La température doit être en ___ . Loi combinée : P.V/___ = constante.",words:["constante","kelvin","T","celsius","P"],answers:["constante","kelvin","T"]}]},

  {id:316,subject:'pneu',theme:"Technologie",
   q:"Différence entre compression isotherme, adiabatique et polytropique ?",
   a:"Isotherme : T constante (chaleur évacuée au fur et à mesure), P.V = cte, travail minimal — cas idéal lent. Adiabatique : aucun échange de chaleur, P.Vᵞ = cte, forte montée en température, travail maximal — cas idéal rapide. Polytropique : cas réel intermédiaire, P.Vⁿ = cte avec 1 < n < γ.",
   profCorrection:"• Isotherme : température maintenue constante (toute la chaleur est évacuée). P.V = cte. Travail de compression minimal. Compression lente idéale.\n• Adiabatique : aucun échange thermique avec l'extérieur. P.Vᵞ = cte (γ = cp/cv). La température monte fortement. Travail maximal. Compression rapide idéale.\n• Polytropique : compression réelle, intermédiaire. P.Vⁿ = cte avec 1 < n < γ.",
   wrong:["Isotherme : pas d'échange de chaleur · Adiabatique : température constante (définitions inversées)","Les trois compressions suivent toutes P.V = cte, seul le débit change","La polytropique correspond à n > γ, au-delà de l'adiabatique"],
   blanks:[{text:"Isotherme : ___ constante, P.V = cte. Adiabatique : aucun échange de ___ , P.Vᵞ = cte. Polytropique : 1 < n < ___ .",words:["température","chaleur","γ","pression","volume"],answers:["température","chaleur","γ"]}]},

  {id:317,subject:'pneu',theme:"Technologie",
   q:"Quel est le rôle du filtre dans un circuit pneumatique ?",
   a:"Le filtre retient les impuretés solides (poussières, particules, calamine) et sépare une partie de l'eau condensée présente dans l'air comprimé, pour protéger les organes en aval (distributeurs, vérins). Une cuve avec purge récupère les condensats.",
   profCorrection:"Le filtre épure l'air comprimé : il arrête les particules solides (poussières, oxydes, copeaux) et, par effet centrifuge/déflecteur, sépare une partie de l'eau qui tombe dans la cuve. La purge (manuelle ou automatique) évacue les condensats. But : protéger distributeurs et vérins.",
   wrong:["Le filtre augmente la pression de l'air en le comprimant une seconde fois","Le filtre injecte de l'huile dans l'air pour lubrifier le circuit","Le filtre réchauffe l'air pour éviter toute condensation en aval"],
   blanks:[{text:"Le filtre retient les ___ solides et sépare l'___ dans sa cuve, évacuée par la ___ .",words:["impuretés","eau","purge","huile","pression"],answers:["impuretés","eau","purge"]}]},

  {id:318,subject:'pneu',theme:"Technologie",
   q:"À quoi sert le détendeur-régulateur de pression ?",
   a:"Il abaisse la pression du réseau à une valeur réglée et la maintient stable en aval malgré les variations de débit ou de pression amont. Il garantit une pression de travail constante pour les actionneurs. Souvent équipé d'un manomètre.",
   profCorrection:"Le détendeur-régulateur fixe et stabilise la pression d'utilisation. Il réduit la pression du réseau jusqu'à la valeur de consigne et la maintient constante en aval, quelles que soient les fluctuations de débit ou de pression amont. Un manomètre affiche la pression réglée.",
   wrong:["Il augmente la pression du réseau pour les vérins de forte puissance","Il filtre l'eau et les impuretés contenues dans l'air comprimé","Il transforme l'air comprimé en mouvement de rotation continu"],
   blanks:[{text:"Le détendeur-régulateur ___ la pression réseau à une consigne et la maintient ___ en aval, lue sur un ___ .",words:["abaisse","constante","manomètre","augmente","variable"],answers:["abaisse","constante","manomètre"]}]},

  {id:319,subject:'pneu',theme:"Technologie",
   q:"Quel est le rôle du lubrificateur, et que regroupe l'ensemble FRL ?",
   a:"Le lubrificateur injecte un fin brouillard d'huile dans l'air comprimé pour lubrifier les organes mobiles en aval (joints, pistons de vérins, tiroirs de distributeurs) et réduire l'usure. L'ensemble FRL = Filtre + Régulateur (détendeur) + Lubrificateur, le groupe de conditionnement d'air placé en tête d'installation.",
   profCorrection:"Le lubrificateur ajoute un brouillard d'huile dosé à l'air comprimé : il lubrifie les pièces en mouvement (vérins, distributeurs), limitant frottement et usure.\nL'unité FRL (Filtre–Régulateur–Lubrificateur) conditionne l'air à l'entrée de l'installation : épuration, mise à pression de travail, puis lubrification.",
   wrong:["Le lubrificateur retire l'huile de l'air pour le rendre parfaitement sec","FRL = Frein–Réservoir–Lubrificateur, un sous-ensemble du circuit de freinage","Le lubrificateur sert à refroidir l'air avant son entrée dans les vérins"],
   blanks:[{text:"Le lubrificateur injecte un brouillard d'___ pour réduire l'usure. FRL = ___ + Régulateur + ___ .",words:["huile","Filtre","Lubrificateur","eau","Frein"],answers:["huile","Filtre","Lubrificateur"]}]},

  {id:320,subject:'pneu',theme:"Technologie",
   q:"Différence entre un vérin simple effet et un vérin double effet ?",
   a:"Simple effet : l'air n'agit que dans un sens (course motrice) ; le retour est assuré par un ressort de rappel (ou la charge). Une seule entrée d'air. Double effet : l'air agit dans les DEUX sens (sortie ET rentrée de la tige) via deux orifices d'alimentation ; effort moteur disponible dans les deux directions.",
   profCorrection:"• Vérin simple effet : alimenté d'un seul côté. L'air pousse le piston dans un sens (travail) ; le retour se fait par un ressort de rappel. Économe en air mais effort utile dans un seul sens.\n• Vérin double effet : deux orifices. L'air pousse alternativement de part et d'autre du piston → effort moteur à l'aller comme au retour. Plus polyvalent.",
   wrong:["Simple effet : l'air agit dans les deux sens · Double effet : retour par ressort (définitions inversées)","Simple effet et double effet diffèrent seulement par le diamètre de la tige","Le double effet n'a qu'un orifice et le simple effet en a deux"],
   blanks:[{text:"Le vérin simple effet revient par un ___ de rappel ; le double effet est alimenté des ___ côtés et donne un effort dans les ___ sens.",words:["ressort","deux","deux","un","ressort"],answers:["ressort","deux","deux"]}]},

  {id:321,subject:'pneu',theme:"Technologie",
   q:"Comment calcule-t-on la force (poussée) développée par un vérin ?",
   a:"F = P × S, avec P la pression effective et S la surface du piston. À la sortie de tige : S = π.D²/4 (D = alésage). À la rentrée, la tige occupe de la place : section annulaire S = π.(D²−d²)/4 (d = diamètre tige) → force de retour plus faible. On applique un rendement (~0,85–0,95) pour les frottements.",
   profCorrection:"Force théorique : F = P.S.\n• Course sortie (poussée) : S = π.D²/4 → F_sortie = P.π.D²/4.\n• Course rentrée (traction) : section annulaire S' = π.(D²−d²)/4 → F_rentrée plus faible car la tige réduit la surface utile.\nForce réelle = F théorique × rendement (≈ 0,85 à 0,95) pour tenir compte des frottements des joints.",
   wrong:["F = P/S : la force est inversement proportionnelle à la surface du piston","La force de rentrée est plus grande que celle de sortie car la tige aide","F = P + S : on additionne simplement pression et surface"],
   blanks:[{text:"Poussée d'un vérin : F = P × ___ . À la sortie S = π.D²/___ ; à la rentrée la section est ___ (à cause de la tige).",words:["S","4","annulaire","2","pleine"],answers:["S","4","annulaire"]}]},

  {id:322,subject:'pneu',theme:"Technologie",
   q:"Comment estime-t-on la consommation d'air d'un vérin double effet ?",
   a:"Par cycle, le volume d'air balayé = surface × course (aller + retour), ramené aux conditions atmosphériques en le multipliant par le rapport de compression (P_absolue / P_atmosphérique). On multiplie ensuite par le nombre de cycles par minute pour obtenir le débit (Nl/min). La section annulaire du retour réduit légèrement le volume retour.",
   profCorrection:"Consommation = volume balayé × taux de compression × cadence.\n• Volume balayé par cycle (double effet) ≈ S.course (aller) + S'.course (retour).\n• On le ramène à l'air libre : × (P_abs/P_atm), soit (p_relative + 1)/1.\n• × nombre de cycles/min → débit en litres normaux/min (Nl/min).\nCe débit dimensionne le compresseur et les conduites.",
   wrong:["La consommation ne dépend que du diamètre, pas de la course ni de la pression","On divise le volume balayé par la pression pour obtenir la consommation","La consommation est nulle pour un vérin double effet car l'air est recyclé"],
   blanks:[{text:"Consommation = volume ___ × taux de ___ × nombre de ___ par minute.",words:["balayé","compression","cycles","comprimé","tiges"],answers:["balayé","compression","cycles"]}]},

  {id:323,subject:'pneu',theme:"Technologie",
   q:"À quoi sert un distributeur et que signifie la notation « 5/2 » ?",
   a:"Le distributeur dirige et commute l'air comprimé vers les orifices d'un actionneur (il joue le rôle d'aiguillage/interrupteur de l'air). La notation n/m : n = nombre d'orifices, m = nombre de positions. Un 5/2 a 5 orifices et 2 positions (typique pour piloter un vérin double effet) ; un 3/2 a 3 orifices et 2 positions.",
   profCorrection:"Le distributeur est l'organe de commande qui oriente l'air vers les chambres du vérin et met à l'échappement l'autre chambre. Il « aiguille » le débit.\nNotation orifices/positions : un distributeur a/b → a orifices, b positions.\n• 3/2 : 3 orifices, 2 positions (commande vérin simple effet).\n• 5/2 : 5 orifices, 2 positions (commande vérin double effet).",
   wrong:["5/2 signifie une pression de 5 bars maintenue pendant 2 secondes","Le premier chiffre est le nombre de positions, le second le nombre d'orifices","Un distributeur sert uniquement à filtrer l'air, pas à l'aiguiller"],
   blanks:[{text:"Le distributeur ___ l'air vers l'actionneur. Dans « 5/2 », 5 = nombre d'___ et 2 = nombre de ___ .",words:["dirige","orifices","positions","filtre","bars"],answers:["dirige","orifices","positions"]}]},

  // ---------- THÈME 3 : APPLICATIONS AUTO ----------
  {id:324,subject:'pneu',theme:"Applications auto",examLabel:"Examen — Q3a",
   q:"Examen Q3a — Quel est le rôle du dessicateur (sécheur d'air) sur un poids lourd ?",
   a:"Assécher l'air comprimé fourni par le compresseur, afin d'éviter la condensation d'eau dans le circuit (réservoirs, conduits, cylindres de frein) lorsque l'air chaud se refroidit. Il protège ainsi le système de freinage pneumatique de la corrosion, du gel et des dysfonctionnements.",
   profCorrection:"Le dessicateur assèche l'air échauffé par le compresseur afin d'éviter la condensation de l'eau qu'il contient lors du refroidissement dans les réservoirs, conduits, cylindres de frein, etc. Air sec = pas d'eau dans le circuit → pas de corrosion, pas de gel, freinage fiable.",
   wrong:["Refroidir l'air pour augmenter la pression de freinage du poids lourd","Ajouter de l'huile dans l'air pour lubrifier les cylindres de frein","Augmenter le débit d'air vers les réservoirs en supprimant les pertes de charge"],
   blanks:[{text:"Le dessicateur ___ l'air du compresseur pour éviter la ___ d'eau lors du ___ dans les réservoirs et cylindres de frein.",words:["assèche","condensation","refroidissement","comprime","chauffage"],answers:["assèche","condensation","refroidissement"]}]},

  {id:325,subject:'pneu',theme:"Applications auto",examLabel:"Examen — Q3a",
   q:"Examen Q3a — Annote le schéma du dessicateur : que représentent les repères 1, 3, 4, 5, 21 et 22 ?",
   a:"1 = Arrivée d'air (en provenance du compresseur) · 3 = Drain d'évacuation de l'eau · 4 = Commande de régulation · 5 = Échappement du régulateur · 21 = Sortie vers les réservoirs · 22 = Sortie vers le réservoir de régénération.",
   profCorrection:"Annotation du dessicateur :\n1 — Arrivée d'air (provenant du compresseur)\n3 — Drain d'évacuation de l'eau\n4 — Commande de régulation\n5 — Échappement du régulateur\n21 — Sortie vers les réservoirs\n22 — Sortie vers le réservoir de régénération",
   wrong:["1 = sortie vers réservoirs · 3 = arrivée d'air · 5 = drain d'évacuation de l'eau","21 = arrivée du compresseur · 22 = commande de régulation · 4 = échappement","1 = échappement régulateur · 3 = sortie régénération · 4 = drain d'eau"],
   blanks:[{text:"Repère 1 = ___ d'air (compresseur). Repère 3 = drain d'évacuation de l'___ . Repère 22 = sortie vers le réservoir de ___ .",words:["Arrivée","eau","régénération","sortie","huile"],answers:["Arrivée","eau","régénération"]}]},

  {id:326,subject:'pneu',theme:"Applications auto",examLabel:"Examen — Q3b",
   q:"Examen Q3b — Explique le fonctionnement du dessicateur (séchage et régénération).",
   a:"Un déshydratant (dessiccant) absorbe le condensat de l'air qui le traverse. À chaque phase de décharge, la valve de drainage au fond s'ouvre et le condensat est évacué. La cartouche se régénère en faisant passer de l'air sec issu d'un réservoir dédié (régénération) à contre-courant. Une valve de protection s'ouvre si la pression dépasse ~14,3 bars, et une valve de remplissage raccordée au circuit complète l'ensemble.",
   profCorrection:"Le dessicateur contient un déshydratant qui absorbe le condensat. À chaque phase de décharge, la valve de drainage au fond s'ouvre et le condensat est vidangé. On réalise en même temps le séchage/régénération de la masse déshydratante à l'aide de l'air d'un réservoir dédié (réservoir de régénération), ce qui empêche l'eau de geler dans les valves de drainage (un serpentin de chauffage au fond peut être prévu). Le dessicateur possède une valve de protection qui s'ouvre si la pression du système dépasse ≈ 14,3 bars, et une valve de remplissage raccordée au dessicateur via un circuit.",
   wrong:["Il chauffe l'air en permanence pour évaporer l'eau, sans aucun déshydratant","La régénération se fait en injectant de l'eau pour nettoyer la cartouche","La valve de protection s'ouvre en dessous de 1 bar pour vidanger l'air sec"],
   blanks:[{text:"Un ___ absorbe le condensat ; la valve de ___ au fond évacue l'eau. La ___ utilise l'air d'un réservoir dédié. La valve de protection s'ouvre vers ___ bars.",words:["déshydratant","drainage","régénération","14,3","filtre"],answers:["déshydratant","drainage","régénération","14,3"]}]},

  {id:327,subject:'pneu',theme:"Applications auto",
   q:"Quel est le principe général du freinage pneumatique sur poids lourd ?",
   a:"Un compresseur alimente des réservoirs d'air comprimé. À l'action sur la pédale, un distributeur (valve de frein) envoie l'air comprimé vers les cylindres/récepteurs de frein de chaque roue, qui appliquent les garnitures. Le circuit est généralement double (essieux avant/arrière séparés) pour la sécurité, et l'air est asséché par le dessicateur en amont.",
   profCorrection:"Principe : le compresseur (entraîné par le moteur) remplit des réservoirs d'air comprimé via le dessicateur. La pédale agit sur la valve de frein (distributeur), qui module la pression envoyée aux cylindres de frein de chaque essieu. La pression pousse une membrane/piston qui actionne les mâchoires ou plaquettes.\nLe circuit est dédoublé (au moins deux circuits indépendants) : en cas de défaillance d'un circuit, l'autre conserve une capacité de freinage → sécurité.",
   wrong:["Le freinage poids lourd est purement hydraulique, sans air comprimé","Un seul circuit unique alimente toutes les roues, sans redondance de sécurité","C'est le vide (dépression) qui serre les freins, comme un servofrein essence"],
   blanks:[{text:"Le ___ remplit des réservoirs d'air. La pédale agit sur la valve de frein qui envoie l'air aux ___ de frein. Le circuit est ___ pour la sécurité.",words:["compresseur","cylindres","double","moteur","simple"],answers:["compresseur","cylindres","double"]}]},

  {id:328,subject:'pneu',theme:"Applications auto",
   q:"Comment fonctionne le frein à ressort (cylindre tristop) et pourquoi est-il « à sécurité positive » ?",
   a:"Dans le cylindre de frein de stationnement/secours, un puissant ressort tend à serrer le frein ; c'est la pression d'air qui comprime ce ressort et MAINTIENT le frein desserré. En cas de chute de pression (fuite, panne, coupure moteur), le ressort se détend et SERRE automatiquement les freins. La sécurité est « positive » : l'absence d'air = freins serrés, donc le véhicule ne peut pas partir librement.",
   profCorrection:"Le cylindre à ressort (combiné service + ressort) : un ressort de forte raideur applique le frein. En fonctionnement, l'air comprimé comprime ce ressort et libère le frein (desserré). Si la pression chute (fuite, rupture de conduite, arrêt moteur, frein de parking actionné), le ressort se détend et serre les freins automatiquement.\nC'est une sécurité positive : la défaillance (perte d'air) conduit à l'état sûr (freins serrés), et non au relâchement.",
   wrong:["L'air comprimé serre le frein et le ressort le desserre : sans air, le véhicule roule libre","Le ressort n'a qu'un rôle de rappel de pédale, sans lien avec la sécurité","Le frein à ressort se serre uniquement quand la pression dépasse le maximum"],
   blanks:[{text:"La pression d'air comprime le ressort et maintient le frein ___ . En cas de chute de pression, le ressort ___ le frein : sécurité ___ .",words:["desserré","serre","positive","serré","négative"],answers:["desserré","serre","positive"]}]},

  {id:329,subject:'pneu',theme:"Applications auto",
   q:"Pourquoi le circuit de freinage pneumatique d'un poids lourd est-il à plusieurs réservoirs/circuits ?",
   a:"Pour la sécurité et la disponibilité. Plusieurs réservoirs et au moins deux circuits indépendants (typiquement avant / arrière, plus stationnement et accessoires) garantissent qu'une fuite ou rupture sur un circuit ne supprime pas tout le freinage : l'autre circuit reste opérationnel. Des valves anti-retour isolent les réservoirs.",
   profCorrection:"Le circuit est segmenté (plusieurs réservoirs + circuits indépendants : essieu AV, essieu AR, stationnement/secours, accessoires) afin d'assurer un freinage de secours en cas de défaillance d'un circuit. Des clapets anti-retour empêchent qu'une fuite vide tous les réservoirs. Objectif : sécurité (redondance) et réserve d'air suffisante.",
   wrong:["Pour augmenter la pression maximale en additionnant celle de chaque réservoir","Parce qu'un seul gros réservoir coûterait plus cher à fabriquer","Pour pouvoir rouler sans compresseur grâce à une réserve infinie d'air"],
   blanks:[{text:"Plusieurs circuits ___ assurent un freinage de ___ si l'un fuit. Des clapets ___-retour isolent les réservoirs.",words:["indépendants","secours","anti","communs","de service"],answers:["indépendants","secours","anti"]}]},

];


// ===================== DATA : LÉGISLATION =====================
const QUESTIONS_LEGIS = [
 {
  "id": 401,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Qu'est-ce qu'un contrat de travail ?",
  "a": "Un contrat par lequel un travailleur s'engage, en échange d'une rémunération, à effectuer un travail déterminé sous l'autorité d'une autre personne : l'employeur.",
  "wrong": [
   "Un contrat par lequel une personne fournit un service à un client, en toute indépendance, contre paiement d'une facture.",
   "Un contrat par lequel un apprenti suit une formation chez un patron qui s'engage à lui enseigner un métier.",
   "Un accord entre organisations syndicales et patronales qui fixe les conditions de travail de tout un secteur."
  ],
  "blanks": [
   {
    "text": "Le travailleur effectue un travail en échange d'une ___, sous l'___ de l'___.",
    "words": [
     "rémunération",
     "autorité",
     "employeur",
     "indemnité",
     "assurance",
     "ONSS"
    ],
    "answers": [
     "rémunération",
     "autorité",
     "employeur"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 402,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Quels sont les 3 éléments sans lesquels il n'y a pas de contrat de travail ?",
  "a": "Le travail, la rémunération et le lien de subordination (autorité).",
  "wrong": [
   "Un écrit signé, une période d'essai et une rémunération.",
   "Le travail, un horaire fixe et une inscription à la mutuelle.",
   "La rémunération, une clause de non-concurrence et un préavis."
  ],
  "blanks": [
   {
    "text": "Les 3 éléments sont le ___, la ___ et le lien de ___.",
    "words": [
     "travail",
     "rémunération",
     "subordination",
     "écrit",
     "concurrence",
     "essai"
    ],
    "answers": [
     "travail",
     "rémunération",
     "subordination"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 403,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Que signifie « contrat synallagmatique » ?",
  "a": "Chaque partie a des droits et des obligations.",
  "wrong": [
   "Seul le travailleur a des obligations envers l'employeur.",
   "Le contrat doit obligatoirement être écrit et signé.",
   "Le contrat est conclu pour une durée déterminée."
  ],
  "blanks": [
   {
    "text": "Dans un contrat synallagmatique, chaque partie a des ___ et des ___.",
    "words": [
     "droits",
     "obligations",
     "clauses",
     "primes",
     "sanctions"
    ],
    "answers": [
     "droits",
     "obligations"
    ]
   }
  ]
 },
 {
  "id": 404,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Qu'est-ce que le lien hiérarchique (subordination) entre employeur et travailleur ?",
  "a": "Le pouvoir de l'employeur de donner des ordres au travailleur et de vérifier qu'ils sont exécutés.",
  "wrong": [
   "Le pouvoir du travailleur de choisir librement ses horaires et ses tâches.",
   "Le droit de l'employeur de fixer seul et de modifier à tout moment la rémunération.",
   "La collaboration d'égal à égal entre deux entreprises indépendantes."
  ],
  "blanks": [
   {
    "text": "L'employeur peut donner des ___ et vérifier qu'ils sont ___.",
    "words": [
     "ordres",
     "exécutés",
     "conseils",
     "payés",
     "signés"
    ],
    "answers": [
     "ordres",
     "exécutés"
    ]
   }
  ]
 },
 {
  "id": 405,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Un contrat de travail doit-il obligatoirement être écrit ?",
  "a": "Non. Un CDI à temps plein se conclut par le seul échange des consentements. Un écrit est exigé dans certains cas (CDD, temps partiel, travail nettement défini, certaines clauses).",
  "wrong": [
   "Oui, tout contrat de travail non écrit est nul.",
   "Oui, sauf si le salaire est inférieur à 3 500 € par mois.",
   "Non, aucun type de contrat ni aucune clause n'exige jamais d'écrit."
  ],
  "blanks": [
   {
    "text": "Un CDI à temps plein se conclut par le seul échange des ___. Un CDD exige un ___.",
    "words": [
     "consentements",
     "écrit",
     "salaires",
     "préavis",
     "ordres"
    ],
    "answers": [
     "consentements",
     "écrit"
    ]
   }
  ],
  "warn": "Ta synthèse dit « pas nécessairement écrit ». C'est vrai pour le CDI à temps plein, mais pas pour un CDD, un temps partiel ou certaines clauses."
 },
 {
  "id": 406,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Un CDD n'a pas été constaté par écrit au plus tard à l'entrée en service. Que se passe-t-il ?",
  "a": "Il est censé être conclu pour une durée indéterminée (CDI).",
  "wrong": [
   "Le contrat est nul et le travailleur ne peut pas être payé.",
   "L'employeur dispose de 3 jours ouvrables pour le régulariser.",
   "Il reste un CDD si le travailleur a marqué son accord oralement."
  ],
  "blanks": [
   {
    "text": "Sans écrit à l'entrée en service, le CDD devient un ___.",
    "words": [
     "CDI",
     "CDD",
     "stage",
     "intérim"
    ],
    "answers": [
     "CDI"
    ]
   }
  ]
 },
 {
  "id": 407,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Quels éléments trouve-t-on dans un contrat de travail ?",
  "a": "L'identité des parties et leur domicile, la nature du travail, le lieu et l'horaire, la rémunération, la date de début, la commission paritaire compétente, les avantages extra-légaux et la clause d'essai éventuelle.",
  "wrong": [
   "Seulement la rémunération et la date de fin, le reste étant fixé par la loi.",
   "La nature du travail, les opinions syndicales du travailleur et son état de santé.",
   "L'identité de l'employeur, le chiffre d'affaires de l'entreprise et le salaire des collègues."
  ],
  "blanks": [
   {
    "text": "Le contrat mentionne la nature du ___, le lieu et l'___, la ___ et la date de début.",
    "words": [
     "travail",
     "horaire",
     "rémunération",
     "syndicat",
     "pension",
     "mutuelle"
    ],
    "answers": [
     "travail",
     "horaire",
     "rémunération"
    ]
   }
  ],
  "warn": "Ta synthèse ne liste que 4 éléments. Le cours ajoute l'identité et le domicile des parties, la commission paritaire, les avantages extra-légaux et la clause d'essai éventuelle.",
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 408,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Quel est le principe pour la preuve d'un acte juridique de plus de 3 500 € ?",
  "a": "Un écrit est nécessaire comme mode de preuve.",
  "wrong": [
   "Deux témoins suffisent dans tous les cas.",
   "La parole de l'employeur fait foi.",
   "Aucune preuve n'est demandée si les parties se connaissent."
  ],
  "blanks": [
   {
    "text": "Au-delà de ___ €, un ___ est nécessaire comme preuve.",
    "words": [
     "3500",
     "écrit",
     "375",
     "témoin",
     "2500"
    ],
    "answers": [
     "3500",
     "écrit"
    ]
   }
  ]
 },
 {
  "id": 409,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "En l'absence d'écrit, comment prouver le contrat de travail ?",
  "a": "Le travailleur peut le prouver par toute voie de droit. Cette règle ne bénéficie pas à l'employeur.",
  "wrong": [
   "L'employeur peut le prouver par toute voie de droit, mais pas le travailleur.",
   "Aucune des deux parties ne peut rien prouver : le contrat n'existe pas.",
   "Seul un jugement prononcé avant l'engagement permet de le prouver."
  ],
  "blanks": [
   {
    "text": "Sans écrit, le ___ peut prouver par toute voie de droit ; cette règle ne bénéficie pas à l'___.",
    "words": [
     "travailleur",
     "employeur",
     "huissier",
     "syndicat",
     "ONEM"
    ],
    "answers": [
     "travailleur",
     "employeur"
    ]
   }
  ]
 },
 {
  "id": 410,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Quelles sont les principales obligations du travailleur ?",
  "a": "Exécuter son travail avec soin, probité et conscience ; suivre les ordres ; s'abstenir de ce qui nuit à la sécurité ; restituer le matériel en bon état.",
  "wrong": [
   "Fournir ses propres outils, assurer les premiers secours et remettre la fiche de paie.",
   "Travailler sans horaire fixe, choisir ses tâches et garder le matériel à la fin du contrat.",
   "Payer les cotisations patronales, établir le règlement de travail et déclarer à la DIMONA."
  ],
  "blanks": [
   {
    "text": "Le travailleur exécute son travail avec soin, ___ et conscience et ___ le matériel en bon état.",
    "words": [
     "probité",
     "restitue",
     "rapidité",
     "conserve",
     "revend"
    ],
    "answers": [
     "probité",
     "restitue"
    ]
   }
  ],
  "warn": "Le cours ajoute : ne pas divulguer les secrets d'affaires et ne pas faire de concurrence déloyale, pendant ET après le contrat.",
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 411,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Quelles sont les principales obligations de l'employeur ?",
  "a": "Faire travailler aux conditions convenues, veiller à la sécurité et à la santé (premiers secours), payer la rémunération, remettre une fiche de paie.",
  "wrong": [
   "Garantir l'emploi à vie, fournir une voiture de fonction et payer une prime mensuelle.",
   "Exécuter le travail avec probité et restituer les instruments en bon état.",
   "Affilier le travailleur à un syndicat, choisir sa mutuelle et déclarer ses impôts à sa place."
  ],
  "blanks": [
   {
    "text": "L'employeur fait travailler, veille à la ___, paie la ___ et remet une ___ de paie.",
    "words": [
     "sécurité",
     "rémunération",
     "fiche",
     "prime",
     "lettre",
     "clause"
    ],
    "answers": [
     "sécurité",
     "rémunération",
     "fiche"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 412,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Sous quelles formes la rémunération peut-elle être versée ?",
  "a": "En espèces ou en nature, fixe et/ou variable.",
  "wrong": [
   "Uniquement en espèces et toujours d'un montant fixe.",
   "Uniquement en nature pendant la première année.",
   "Au choix de l'employeur, y compris en ne payant rien les mois creux."
  ],
  "blanks": [
   {
    "text": "La rémunération peut être en espèces ou en ___, fixe ou ___.",
    "words": [
     "nature",
     "variable",
     "actions",
     "gratuite",
     "orale"
    ],
    "answers": [
     "nature",
     "variable"
    ]
   }
  ]
 },
 {
  "id": 413,
  "subject": "legis",
  "theme": "Le contrat de travail",
  "q": "Quelle est la sanction d'un vice dans la formation du contrat ?",
  "a": "La nullité du contrat.",
  "wrong": [
   "La suspension du contrat.",
   "Le préavis de démission.",
   "L'outplacement."
  ],
  "blanks": [
   {
    "text": "La ___ sanctionne l'existence d'un ___ dans la formation du contrat.",
    "words": [
     "nullité",
     "vice",
     "suspension",
     "retard",
     "préavis"
    ],
    "answers": [
     "nullité",
     "vice"
    ]
   }
  ]
 },
 {
  "id": 414,
  "subject": "legis",
  "theme": "Les clauses",
  "q": "Qu'est-ce que la clause de non-concurrence ?",
  "a": "La clause par laquelle le travailleur s'engage à ne pas faire concurrence à son employeur après la fin du contrat. Elle doit être écrite.",
  "wrong": [
   "La clause qui interdit à l'employeur d'engager un autre travailleur au même poste. Elle peut être orale.",
   "La clause par laquelle le travailleur rembourse ses frais de formation s'il part trop tôt. Elle doit être écrite.",
   "La clause qui interdit au travailleur de démissionner pendant toute la durée du contrat. Elle peut être tacite."
  ],
  "blanks": [
   {
    "text": "La clause de non-concurrence joue ___ la fin du contrat et doit être ___.",
    "words": [
     "après",
     "écrite",
     "avant",
     "orale",
     "pendant"
    ],
    "answers": [
     "après",
     "écrite"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 415,
  "subject": "legis",
  "theme": "Les clauses",
  "q": "Qu'interdit concrètement la clause de non-concurrence au travailleur parti ?",
  "a": "Exercer des activités similaires (à son compte ou chez un concurrent) en utilisant les connaissances particulières acquises dans l'entreprise quittée.",
  "wrong": [
   "Travailler dans n'importe quel secteur, même sans aucun lien avec l'ancienne entreprise.",
   "Parler à ses anciens collègues ou leur rendre visite en dehors des heures de travail.",
   "Toucher des allocations de chômage pendant l'année qui suit son départ."
  ],
  "blanks": [
   {
    "text": "Il ne peut pas exercer d'activités ___ en utilisant les ___ acquises.",
    "words": [
     "similaires",
     "connaissances",
     "différentes",
     "allocations",
     "bénévoles"
    ],
    "answers": [
     "similaires",
     "connaissances"
    ]
   }
  ]
 },
 {
  "id": 416,
  "subject": "legis",
  "theme": "Les clauses",
  "q": "Qu'est-ce que la clause d'écolage ?",
  "a": "La clause par laquelle le travailleur s'engage à rembourser les frais de formation payés par l'employeur s'il quitte l'entreprise avant une certaine date. Elle doit être écrite.",
  "wrong": [
   "La clause qui oblige l'employeur à offrir une formation chaque année. Elle peut être orale.",
   "La clause qui interdit au travailleur de suivre des études pendant son contrat. Elle doit être écrite.",
   "La clause qui fait supporter au travailleur les factures impayées des clients. Elle peut être tacite."
  ],
  "blanks": [
   {
    "text": "Le travailleur rembourse les frais de ___ s'il quitte avant une certaine ___.",
    "words": [
     "formation",
     "date",
     "déplacement",
     "prime",
     "heure"
    ],
    "answers": [
     "formation",
     "date"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 417,
  "subject": "legis",
  "theme": "Les clauses",
  "q": "La période d'essai existe-t-elle encore ?",
  "a": "Le principe est supprimé depuis le 1/01/2014. Elle subsiste pour les contrats d'étudiant et d'intérim.",
  "wrong": [
   "Oui, elle est redevenue obligatoire pour tous les contrats.",
   "Non, elle a totalement disparu, y compris pour les étudiants.",
   "Oui, mais uniquement pour les CDI des employés."
  ],
  "blanks": [
   {
    "text": "La clause d'essai est supprimée depuis ___, sauf pour les contrats d'___ et d'intérim.",
    "words": [
     "2014",
     "étudiant",
     "1978",
     "ouvrier",
     "employé"
    ],
    "answers": [
     "2014",
     "étudiant"
    ]
   }
  ],
  "warn": "Ta synthèse dit qu'elle est « redevenue obligatoire » : c'est faux. Cours : supprimée depuis le 1/01/2014, maintenue pour étudiants et intérimaires."
 },
 {
  "id": 418,
  "subject": "legis",
  "theme": "Les clauses",
  "q": "Combien de temps dure l'essai d'un contrat d'étudiant et comment y mettre fin ?",
  "a": "3 jours. Pendant ces jours, les deux parties peuvent rompre sans préavis ni indemnité.",
  "wrong": [
   "7 jours, avec un préavis d'une semaine pour les deux parties.",
   "3 jours, mais seul l'employeur peut rompre et il doit une indemnité.",
   "1 mois, sans préavis pour le travailleur uniquement."
  ],
  "blanks": [
   {
    "text": "Essai étudiant : ___ jours, rupture sans ___ ni indemnité.",
    "words": [
     "3",
     "préavis",
     "7",
     "salaire",
     "écrit"
    ],
    "answers": [
     "3",
     "préavis"
    ]
   }
  ]
 },
 {
  "id": 419,
  "subject": "legis",
  "theme": "Les clauses",
  "q": "Avant 2014, quel était le préavis pendant la période d'essai ?",
  "a": "Une semaine pour les employés et aucun préavis pour les ouvriers.",
  "wrong": [
   "Une semaine pour les ouvriers et aucun préavis pour les employés.",
   "Un mois pour tous les travailleurs.",
   "Trois jours pour les employés et une semaine pour les ouvriers."
  ],
  "blanks": [
   {
    "text": "Ancien essai : une semaine pour les ___, aucun préavis pour les ___.",
    "words": [
     "employés",
     "ouvriers",
     "étudiants",
     "intérimaires"
    ],
    "answers": [
     "employés",
     "ouvriers"
    ]
   }
  ],
  "warn": "Ta synthèse écrit « une semaine pour les travailleurs » : c'est « pour les employés »."
 },
 {
  "id": 420,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Que signifie la suspension des effets du contrat de travail ?",
  "a": "Le contrat existe toujours, mais ses effets sont suspendus temporairement.",
  "wrong": [
   "Le contrat est rompu définitivement et un préavis commence.",
   "Le contrat est annulé pour le passé et le présent.",
   "Le contrat continue normalement et tous ses effets sont doublés."
  ],
  "blanks": [
   {
    "text": "Le contrat ___ toujours, mais ses ___ sont suspendus.",
    "words": [
     "existe",
     "effets",
     "disparaît",
     "parties",
     "clauses"
    ],
    "answers": [
     "existe",
     "effets"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 421,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Cite des événements d'une carrière qui suspendent les effets du contrat.",
  "a": "Congé de maternité, maladie ou accident de la vie privée, maladie professionnelle, accident du travail, vacances annuelles.",
  "wrong": [
   "Licenciement, démission, départ à la pension et fin d'un CDD.",
   "Augmentation de salaire, changement d'horaire, promotion et prime de fin d'année.",
   "Signature du contrat, remise de la fiche de paie, élections sociales et DIMONA."
  ],
  "blanks": [
   {
    "text": "Exemples : congé de ___, ___ du travail, vacances ___.",
    "words": [
     "maternité",
     "accident",
     "annuelles",
     "pension",
     "préavis",
     "payantes"
    ],
    "answers": [
     "maternité",
     "accident",
     "annuelles"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 422,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Quelles sont les 3 causes générales de suspension d'un contrat (droit des obligations) ?",
  "a": "L'accord des parties, l'exception d'inexécution et la force majeure.",
  "wrong": [
   "La faute grave, le préavis et l'indemnité compensatoire.",
   "La clause d'essai, la clause d'écolage et la non-concurrence.",
   "La démission, le licenciement et la pension."
  ],
  "blanks": [
   {
    "text": "L'___ des parties, l'exception d'___ et la force ___.",
    "words": [
     "accord",
     "inexécution",
     "majeure",
     "avis",
     "exécution",
     "publique"
    ],
    "answers": [
     "accord",
     "inexécution",
     "majeure"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 423,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Quel est l'effet d'un cas de force majeure temporaire ou définitif ?",
  "a": "Temporaire : le contrat est suspendu. Définitif : le contrat est dissous.",
  "wrong": [
   "Temporaire : le contrat est dissous. Définitif : il est suspendu.",
   "Dans les deux cas, l'employeur doit prester un préavis.",
   "Dans les deux cas, le contrat continue et la rémunération double."
  ],
  "blanks": [
   {
    "text": "Force majeure temporaire : contrat ___. Définitive : contrat ___.",
    "words": [
     "suspendu",
     "dissous",
     "prolongé",
     "annulé",
     "doublé"
    ],
    "answers": [
     "suspendu",
     "dissous"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 424,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Quand le préavis commence-t-il à courir ?",
  "a": "Le lundi qui suit la semaine pendant laquelle il a été notifié.",
  "wrong": [
   "Le jour même de la notification.",
   "Le premier jour du mois qui suit la notification.",
   "Le vendredi de la semaine de la notification."
  ],
  "blanks": [
   {
    "text": "Le préavis prend cours le ___ qui suit la ___ de notification.",
    "words": [
     "lundi",
     "semaine",
     "vendredi",
     "journée",
     "mois"
    ],
    "answers": [
     "lundi",
     "semaine"
    ]
   }
  ]
 },
 {
  "id": 425,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Quelles causes suspendent le délai de préavis ?",
  "a": "Vacances annuelles, congé de maternité, incapacité de travail, intempéries ou raisons économiques, détention préventive, repos compensatoire en flexibilité, crédit-temps complet.",
  "wrong": [
   "Les week-ends, les réunions syndicales et la recherche d'un nouvel emploi.",
   "Uniquement la maladie de l'employeur et la fermeture annuelle de la banque.",
   "Aucune : un préavis n'est jamais suspendu, quel que soit l'auteur du congé."
  ],
  "blanks": [
   {
    "text": "Le préavis est suspendu par les vacances ___, le congé de ___ et l'___ de travail.",
    "words": [
     "annuelles",
     "maternité",
     "incapacité",
     "scolaires",
     "paternel",
     "offre"
    ],
    "answers": [
     "annuelles",
     "maternité",
     "incapacité"
    ]
   }
  ],
  "warn": "Ta synthèse cite 4 causes ; le cours en ajoute (détention préventive, repos compensatoire en flexibilité, crédit-temps complet). Et le préavis de DÉMISSION n'est jamais suspendu.",
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 426,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Qu'est-ce que la faute grave (motif grave) ?",
  "a": "Une faute qui rend immédiatement et définitivement impossible toute collaboration : elle rompt la confiance.",
  "wrong": [
   "Toute erreur commise au travail, même involontaire et due à un manque de compétence.",
   "Une faute qui autorise une retenue sur salaire mais pas la fin du contrat.",
   "Un conflit passager avec un supérieur, réglé par un avertissement."
  ],
  "blanks": [
   {
    "text": "La faute grave rend ___ et définitivement impossible toute ___.",
    "words": [
     "immédiatement",
     "collaboration",
     "progressivement",
     "rémunération",
     "temporairement"
    ],
    "answers": [
     "immédiatement",
     "collaboration"
    ]
   }
  ],
  "warn": "Vol et absences sont des exemples possibles, pas automatiques : le juge apprécie la gravité. Le cours cite de petits vols non retenus comme motif grave.",
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 427,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Dans quel délai faut-il donner congé pour motif grave ?",
  "a": "Au plus tard dans les 3 jours ouvrables de la connaissance de la faute.",
  "wrong": [
   "Au plus tard dans les 3 semaines de la connaissance de la faute.",
   "Dans les 30 jours calendrier de la faute.",
   "Le lundi qui suit la semaine de la faute."
  ],
  "blanks": [
   {
    "text": "___ jours ___ à partir de la ___ des faits.",
    "words": [
     "3",
     "ouvrables",
     "connaissance",
     "7",
     "calendrier",
     "date"
    ],
    "answers": [
     "3",
     "ouvrables",
     "connaissance"
    ]
   }
  ],
  "warn": "Il y a un second délai de 3 jours ouvrables pour notifier les motifs par écrit (recommandé, huissier ou remise en main propre signée).",
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 428,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "La démission et le chômage : que peut-on faire une seule fois dans sa carrière ?",
  "a": "Depuis le 1/03/2026, obtenir des allocations de chômage après une démission (« droit au rebond »), sous conditions, dont environ 10 ans de travail.",
  "wrong": [
   "Démissionner : une seconde démission est interdite par la loi.",
   "Être licencié avec un préavis.",
   "Démissionner sans aucun préavis et sans motif."
  ],
  "blanks": [
   {
    "text": "Le droit au rebond s'utilise ___ fois, après environ ___ ans de travail.",
    "words": [
     "une",
     "10",
     "deux",
     "5",
     "trois"
    ],
    "answers": [
     "une",
     "10"
    ]
   }
  ],
  "warn": "Ta synthèse dit « une démission permise pendant la carrière » : on peut démissionner plusieurs fois. Ce qui est limité, c'est le chômage après démission (ONEM, réforme 2026). Hors cours : vérifie ce que le prof attend."
 },
 {
  "id": 429,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Qui est protégé contre le licenciement ?",
  "a": "La femme enceinte, le délégué syndical, le délégué du personnel au conseil d'entreprise ou au CPPT.",
  "wrong": [
   "Tous les travailleurs ayant plus d'un an d'ancienneté, sans exception.",
   "Uniquement les employés, jamais les ouvriers.",
   "Les étudiants, les intérimaires et les travailleurs en préavis."
  ],
  "blanks": [
   {
    "text": "Sont protégés : la femme ___, le délégué ___ et le délégué au ___ d'entreprise.",
    "words": [
     "enceinte",
     "syndical",
     "conseil",
     "mariée",
     "commercial",
     "chef"
    ],
    "answers": [
     "enceinte",
     "syndical",
     "conseil"
    ]
   }
  ],
  "warn": "La protection n'est pas absolue : elle interdit surtout de licencier pour un motif lié à la protection, sous peine d'indemnité.",
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 430,
  "subject": "legis",
  "theme": "Suspension et fin",
  "q": "Qu'est-ce que l'outplacement (reclassement professionnel) ?",
  "a": "L'ensemble des services payés par l'employeur à un opérateur spécialisé, au bénéfice d'un travailleur licencié.",
  "wrong": [
   "Le transfert d'un travailleur vers une filiale à l'étranger, payé par l'ONEM.",
   "L'indemnité versée au travailleur qui démissionne pour créer son entreprise.",
   "Le remplacement temporaire d'un travailleur malade par un intérimaire."
  ],
  "blanks": [
   {
    "text": "Services payés par l'___ à un opérateur spécialisé, pour un travailleur ___.",
    "words": [
     "employeur",
     "licencié",
     "ONEM",
     "démissionnaire",
     "syndicat"
    ],
    "answers": [
     "employeur",
     "licencié"
    ]
   }
  ]
 },
 {
  "id": 431,
  "subject": "legis",
  "theme": "Le collectif",
  "q": "Comment est composée une commission paritaire ?",
  "a": "De représentants des travailleurs et de représentants des employeurs.",
  "wrong": [
   "Uniquement de représentants des travailleurs.",
   "De juges du tribunal du travail et de ministres.",
   "De l'employeur et de son secrétariat social."
  ],
  "blanks": [
   {
    "text": "Elle réunit des représentants des ___ et des ___.",
    "words": [
     "travailleurs",
     "employeurs",
     "juges",
     "clients",
     "ministres"
    ],
    "answers": [
     "travailleurs",
     "employeurs"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 432,
  "subject": "legis",
  "theme": "Le collectif",
  "q": "Quelles sont les missions de la commission paritaire ?",
  "a": "Établir des conventions collectives de travail, négocier les éléments essentiels des contrats et fixer les rémunérations minimales.",
  "wrong": [
   "Juger les litiges individuels et prononcer les licenciements.",
   "Payer les salaires et percevoir les cotisations sociales.",
   "Signer chaque contrat de travail individuel à la place de l'employeur."
  ],
  "blanks": [
   {
    "text": "Elle établit des ___ collectives et fixe les rémunérations ___.",
    "words": [
     "conventions",
     "minimales",
     "sanctions",
     "maximales",
     "assurances"
    ],
    "answers": [
     "conventions",
     "minimales"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 433,
  "subject": "legis",
  "theme": "Le collectif",
  "q": "Qu'est-ce qu'une convention collective de travail (CCT) ?",
  "a": "Un accord écrit conclu entre des organisations syndicales et des organisations patronales ou un ou plusieurs employeurs.",
  "wrong": [
   "Un contrat oral entre un travailleur et son employeur sur son salaire personnel.",
   "Une loi votée au Parlement qui remplace tous les contrats individuels.",
   "Le règlement rédigé par l'employeur seul pour fixer les horaires."
  ],
  "blanks": [
   {
    "text": "Une CCT est un accord ___ entre organisations ___ et employeurs ou leurs organisations.",
    "words": [
     "écrit",
     "syndicales",
     "oral",
     "politiques",
     "sportives"
    ],
    "answers": [
     "écrit",
     "syndicales"
    ]
   }
  ],
  "examLabel": "⭐ EXAM"
 },
 {
  "id": 434,
  "subject": "legis",
  "theme": "Le collectif",
  "q": "À quels niveaux une CCT peut-elle être conclue ?",
  "a": "Au niveau national (Conseil national du travail), au niveau d'un secteur (commission paritaire) ou d'une entreprise.",
  "wrong": [
   "Uniquement au niveau de chaque travailleur.",
   "Uniquement au niveau européen.",
   "Au niveau communal, par le bourgmestre."
  ],
  "blanks": [
   {
    "text": "CCT au Conseil national du ___, en commission ___ ou en ___.",
    "words": [
     "travail",
     "paritaire",
     "entreprise",
     "commune",
     "parlementaire",
     "famille"
    ],
    "answers": [
     "travail",
     "paritaire",
     "entreprise"
    ]
   }
  ],
  "warn": "Ce point n'est pas détaillé dans ta synthèse : il vient du cours."
 }
];

// ===================== ITEMS (CAISSES) =====================
const ITEMS = {
  f1:[
    {name:"Max Verstappen",emoji:"🦁",rarity:"rare",cat:"f1"},{name:"Lewis Hamilton",emoji:"🌍",rarity:"rare",cat:"f1"},
    {name:"Charles Leclerc",emoji:"🔴",rarity:"common",cat:"f1"},{name:"Lando Norris",emoji:"🧡",rarity:"common",cat:"f1"},
    {name:"Fernando Alonso",emoji:"🔵",rarity:"rare",cat:"f1"},{name:"George Russell",emoji:"💙",rarity:"common",cat:"f1"},
    {name:"Ayrton Senna",emoji:"🌧️",rarity:"legendary",cat:"f1"},{name:"Michael Schumacher",emoji:"👑",rarity:"legendary",cat:"f1"},
    {name:"Jim Clark",emoji:"🌟",rarity:"legendary",cat:"f1"},{name:"Nico Rosberg",emoji:"🏆",rarity:"epic",cat:"f1"},
    {name:"Kimi Räikkönen",emoji:"🧊",rarity:"epic",cat:"f1"},{name:"Sebastian Vettel",emoji:"🔴",rarity:"rare",cat:"f1"},
    {name:"McLaren MP4/4",emoji:"🏎️",rarity:"legendary",cat:"f1"},{name:"Ferrari F2004",emoji:"🏆",rarity:"legendary",cat:"f1"},
    {name:"Red Bull RB19",emoji:"👑",rarity:"epic",cat:"f1"},{name:"Williams FW14B",emoji:"⚡",rarity:"epic",cat:"f1"},
  ],
  rallye:[
    {name:"Sébastien Loeb",emoji:"🐦",rarity:"legendary",cat:"rallye"},{name:"Sébastien Ogier",emoji:"🇫🇷",rarity:"epic",cat:"rallye"},
    {name:"Carlos Sainz Sr.",emoji:"🌵",rarity:"rare",cat:"rallye"},{name:"Thierry Neuville",emoji:"🇧🇪",rarity:"rare",cat:"rallye"},
    {name:"Walter Röhrl",emoji:"🏔️",rarity:"epic",cat:"rallye"},{name:"Colin McRae",emoji:"🏴󠁧󠁢󠁳󠁣󠁴󠁿",rarity:"legendary",cat:"rallye"},
    {name:"Subaru Impreza WRC",emoji:"🔵",rarity:"rare",cat:"rallye"},{name:"Mitsubishi Lancer Evo",emoji:"🟡",rarity:"rare",cat:"rallye"},
    {name:"Lancia Delta HF",emoji:"🇮🇹",rarity:"epic",cat:"rallye"},{name:"Audi Quattro S1",emoji:"⚪",rarity:"legendary",cat:"rallye"},
    {name:"Peugeot 205 T16",emoji:"🦁",rarity:"epic",cat:"rallye"},{name:"Toyota GR Yaris WRC",emoji:"🔴",rarity:"common",cat:"rallye"},
    {name:"Rallye Monte-Carlo",emoji:"🎰",rarity:"rare",cat:"rallye"},{name:"Safari Rally Kenya",emoji:"🦁",rarity:"epic",cat:"rallye"},
    {name:"Rallye Dakar",emoji:"🏜️",rarity:"legendary",cat:"rallye"},
  ],
  endurance:[
    {name:"Porsche 917",emoji:"🟦",rarity:"legendary",cat:"endurance"},{name:"Ferrari 250 GTO",emoji:"🔴",rarity:"legendary",cat:"endurance"},
    {name:"McLaren F1 GTR",emoji:"🏎️",rarity:"epic",cat:"endurance"},{name:"Ford GT40",emoji:"🇺🇸",rarity:"epic",cat:"endurance"},
    {name:"24h du Mans",emoji:"🏁",rarity:"legendary",cat:"endurance"},{name:"Circuit Spa 24h",emoji:"⛈️",rarity:"rare",cat:"endurance"},
    {name:"Tom Kristensen",emoji:"🥇",rarity:"epic",cat:"endurance"},{name:"Jacky Ickx",emoji:"🇧🇪",rarity:"rare",cat:"endurance"},
    {name:"Toyota GR010 Hypercar",emoji:"🇯🇵",rarity:"rare",cat:"endurance"},{name:"Nürburgring 24h",emoji:"🟢",rarity:"epic",cat:"endurance"},
    {name:"Bugatti EB110",emoji:"🔵",rarity:"rare",cat:"endurance"},{name:"Lamborghini Huracán GT3",emoji:"🟡",rarity:"common",cat:"endurance"},
    {name:"Drift King Keiichi",emoji:"💨",rarity:"epic",cat:"endurance"},{name:"Pikes Peak 1994",emoji:"⛰️",rarity:"legendary",cat:"endurance"},
    {name:"Gymkhana Ken Block",emoji:"🔥",rarity:"rare",cat:"endurance"},
  ],
  circuits:[
    {name:"Spa-Francorchamps",emoji:"🇧🇪",rarity:"legendary",cat:"circuits"},
    {name:"Nordschleife",emoji:"🌲",rarity:"legendary",cat:"circuits"},
    {name:"Circuit de Monaco",emoji:"🇲🇨",rarity:"legendary",cat:"circuits"},
    {name:"Suzuka",emoji:"🇯🇵",rarity:"epic",cat:"circuits"},
    {name:"Monza",emoji:"🇮🇹",rarity:"epic",cat:"circuits"},
    {name:"Circuit de la Sarthe",emoji:"🌙",rarity:"epic",cat:"circuits"},
    {name:"Mount Panorama Bathurst",emoji:"🏔️",rarity:"epic",cat:"circuits"},
    {name:"Silverstone",emoji:"🇬🇧",rarity:"rare",cat:"circuits"},
    {name:"Interlagos",emoji:"🇧🇷",rarity:"rare",cat:"circuits"},
    {name:"Laguna Seca",emoji:"🌀",rarity:"rare",cat:"circuits"},
    {name:"Imola",emoji:"🏛️",rarity:"rare",cat:"circuits"},
    {name:"Zolder",emoji:"🌳",rarity:"common",cat:"circuits"},
    {name:"Zandvoort",emoji:"🌊",rarity:"common",cat:"circuits"},
    {name:"Red Bull Ring",emoji:"🐂",rarity:"common",cat:"circuits"},
    {name:"Mettet",emoji:"🏍️",rarity:"common",cat:"circuits"},
  ],
};

const ALL_ITEMS = [...ITEMS.f1,...ITEMS.rallye,...ITEMS.endurance,...ITEMS.circuits];

// ===================== STATE =====================
let coins = parseInt(localStorage.getItem('atv2Coins')||'0');
let collection = JSON.parse(localStorage.getItem('atv2Collection')||'[]');
let statsData = JSON.parse(localStorage.getItem('atv2Stats')||'{"answered":0,"correct":0}');
let currentMode='', currentQuestions=[], currentIndex=0, streak=0, sessionCoins=0, answered=false;
let timerInterval=null, timerSeconds=0, difficulty='normal';
let currentSubject='meca';
let blankSubMode = 'choix';
let currentBlankAnswers = [];
let selectedThemes = new Set();
let selfGradeDone = false;
const DIFF_TIMES_MECA = {easy:30,normal:20,hard:15,none:0};
const DIFF_TIMES_THERMO = {easy:60,normal:40,hard:25,none:0};
const DIFF_TIMES_PNEU = {easy:45,normal:30,hard:20,none:0};
const DIFF_TIMES_LEGIS = {easy:45,normal:30,hard:20,none:0};
const PARTIAL_SUBJECTS = ['pneu','legis'];
const SUBJECT_META = {
  meca:{label:'Mécanique',icon:'🔧',badge:'meca',times:DIFF_TIMES_MECA},
  thermo:{label:'Thermodynamique',icon:'🔥',badge:'thermo',times:DIFF_TIMES_THERMO},
  pneu:{label:'Pneumatique',icon:'⚙️',badge:'pneu',times:DIFF_TIMES_PNEU},
  legis:{label:'Législation',icon:'⚖️',badge:'legis',times:DIFF_TIMES_LEGIS},
};
const THEME_ICONS={
  "Fixation des essieux":"⚙️","Les suspensions":"🔧","Transmission intégrale":"🔩","Boîtes automatiques":"⚡","Boîte DSG / Double embrayage":"🎛️",
  "Logique combinatoire":"🔢","Technologie":"🔧","Applications auto":"🚛",
  "Le contrat de travail":"📝","Les clauses":"📌","Suspension et fin":"⏸️","Le collectif":"🤝"
};
// Renvoie le jeu de questions par thèmes selon la matière active (meca ou pneu)
function getThemedQuestions(){ return currentSubject==='legis' ? QUESTIONS_LEGIS : currentSubject==='pneu' ? QUESTIONS_PNEU : QUESTIONS_MECA; }
const CASE_PRICE = 200;
const SELL_PRICES = {common:20,rare:50,epic:150,legendary:400};

function saveAll(){
  localStorage.setItem('atv2Coins',coins);
  localStorage.setItem('atv2Collection',JSON.stringify(collection));
  localStorage.setItem('atv2Stats',JSON.stringify(statsData));
}

// ===================== COINS =====================
function updateCoinDisplay(){
  document.getElementById('coinDisplay').textContent=coins;
  document.getElementById('quizCoins').textContent=sessionCoins;
  const el=document.getElementById('coinsForCases');
  if(el) el.textContent=coins;
  saveAll();
}

function showCoinToast(amount){
  const toast=document.getElementById('coinToast');
  toast.textContent=`+${amount} 🪙`;
  toast.classList.remove('show');
  void toast.offsetWidth;
  toast.classList.add('show');
  const nav=document.getElementById('navCoins');
  nav.classList.remove('bump');
  void nav.offsetWidth;
  nav.classList.add('bump');
}

function getMultiplier(){
  if(streak>=7) return 3;
  if(streak>=4) return 2;
  if(streak>=2) return 1.5;
  return 1;
}

function addCoins(amount){
  coins+=amount; sessionCoins+=amount;
  updateCoinDisplay();
  showCoinToast(amount);
}

// Notation centralisée Bon/Partiel/Raté (+15 / +8 / +0) — utilisée par TOUS les modes Pneumatique.
// statsData.answered est géré par chaque mode ; ici on gère streak, correct et pièces.
function applyGrade(level){
  if(level==='bon'){ streak++; statsData.correct++; addCoins(Math.round(15*getMultiplier())); }
  else if(level==='partiel'){ addCoins(Math.round(8*getMultiplier())); } // streak gelé (ni +1 ni reset)
  else { streak=0; } // raté
  updateStreakBadge();
  saveAll();
}

function updateStats(){
  document.getElementById('statAnswered').textContent=statsData.answered;
  document.getElementById('statCorrect').textContent=statsData.correct;
  document.getElementById('statCollection').textContent=collection.length;
  saveAll();
}

// ===================== NAV =====================
function showScreen(name){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(t=>t.classList.remove('active'));
  document.getElementById('screen-'+name).classList.add('active');
  const map={home:'accueil',quiz:'réviser',caisses:'caisse',collection:'collection'};
  document.querySelectorAll('.nav-tab').forEach(t=>{
    if(t.textContent.toLowerCase().includes(map[name]||name)) t.classList.add('active');
  });
  if(name==='home') updateStats();
  if(name==='caisses') renderCaisses();
  if(name==='collection'){ setCollectionMode('collection',document.querySelector('#screen-collection > .filter-tabs .filter-tab')); }
  if(name==='quiz'){ showSubjectSelect(); }
}

// ===================== SUBJECT / MODE FLOW =====================
function selectSubject(subj){
  currentSubject=subj;
  // Switch to quiz screen without triggering showSubjectSelect
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(t=>t.classList.remove('active'));
  document.getElementById('screen-quiz').classList.add('active');
  document.querySelectorAll('.nav-tab').forEach(t=>{ if(t.textContent.toLowerCase().includes('réviser')) t.classList.add('active'); });
  showModeSelect();
}

function showSubjectSelect(){
  document.getElementById('subjectSelectPane').style.display='block';
  document.getElementById('modeSelectPane').style.display='none';
  document.getElementById('themeSelectPane').style.display='none';
  document.getElementById('examSelectPane').style.display='none';
  document.getElementById('quizContent').style.display='none';
}

function backToSubjectSelect(){
  showSubjectSelect();
}

function showModeSelect(){
  document.getElementById('subjectSelectPane').style.display='none';
  document.getElementById('modeSelectPane').style.display='block';
  document.getElementById('themeSelectPane').style.display='none';
  document.getElementById('examSelectPane').style.display='none';
  document.getElementById('quizContent').style.display='none';

  const badge=document.getElementById('modePaneBadge');
  const meta=SUBJECT_META[currentSubject]||SUBJECT_META.meca;
  badge.className='subject-badge '+meta.badge;
  badge.textContent=meta.icon+' '+meta.label;

  const grid=document.getElementById('modeGrid');
  const modes=[
    {id:'flashcard',icon:'🃏',title:'Flashcards',desc:'Retourne la carte pour révéler la réponse'},
    {id:'mcq',icon:'🎯',title:'QCM',desc:'4 propositions avec correction immédiate'},
    {id:'blank',icon:'✏️',title:'Texte à trou',desc:'Choix de mots ou saisie libre'},
    {id:'open',icon:'✍️',title:'Question ouverte',desc:'Analyse IA + correction du prof'},
  ];
  grid.innerHTML=modes.map(m=>`
    <div class="mode-card" onclick="selectMode('${m.id}')">
      <span class="mode-icon">${m.icon}</span>
      <div class="mode-title">${m.title}</div>
      <div class="mode-desc">${m.desc}</div>
    </div>`).join('');
}

function selectMode(mode){
  currentMode=mode;
  if(currentSubject==='thermo'){
    showExamSelect();
  } else {
    showThemeSelect();
  }
}

function backToModeSelect(){
  showModeSelect();
}

// ===================== THEME SELECT (Meca / Pneu) =====================
function showThemeSelect(){
  document.getElementById('modeSelectPane').style.display='none';
  document.getElementById('themeSelectPane').style.display='block';
  const modeLabels={flashcard:'Flashcards',mcq:'QCM',blank:'Texte à trou',open:'Question ouverte'};
  document.getElementById('modeSubtitle').textContent='Mode : '+modeLabels[currentMode];
  // Badge matière
  const meta=SUBJECT_META[currentSubject]||SUBJECT_META.meca;
  const badge=document.getElementById('themePaneBadge');
  badge.className='subject-badge '+meta.badge;
  badge.textContent=meta.icon+' '+meta.label;
  // Labels des timers selon la matière
  const t=meta.times;
  document.getElementById('themeDiffEasy').textContent=`🟢 Facile ${t.easy}s`;
  document.getElementById('themeDiffNormal').textContent=`🟡 Normal ${t.normal}s`;
  document.getElementById('themeDiffHard').textContent=`🔴 Difficile ${t.hard}s`;
  buildThemeGrid();
}

function buildThemeGrid(){
  const SRC=getThemedQuestions();
  const THEMES=[...new Set(SRC.map(q=>q.theme))];
  const grid=document.getElementById('themeGrid');
  selectedThemes.clear();
  updateStartSelectedBtn();
  grid.innerHTML=THEMES.map(theme=>{
    const count=SRC.filter(q=>q.theme===theme).length;
    return `<div class="theme-btn" onclick="toggleTheme('${theme.replace(/'/g,"\\'")}',this)">
      <span class="theme-emoji">${THEME_ICONS[theme]||'📚'}</span>
      <div class="theme-info"><h3>${theme}</h3><span>${count} questions</span></div>
      <div class="check"></div>
    </div>`;
  }).join('');
}

function toggleTheme(theme,btn){
  if(selectedThemes.has(theme)){selectedThemes.delete(theme);btn.classList.remove('selected');btn.querySelector('.check').textContent='';}
  else{selectedThemes.add(theme);btn.classList.add('selected');btn.querySelector('.check').textContent='✓';}
  updateStartSelectedBtn();
}

function updateStartSelectedBtn(){
  const btn=document.getElementById('startSelectedBtn');
  if(!btn) return;
  const SRC=getThemedQuestions();
  if(selectedThemes.size===0){btn.textContent='Sélectionne un thème';btn.classList.remove('ready');}
  else{
    const total=[...selectedThemes].reduce((acc,t)=>acc+SRC.filter(q=>q.theme===t).length,0);
    btn.textContent=`▶ Lancer (${selectedThemes.size} thème${selectedThemes.size>1?'s':''} · ${total} questions)`;
    btn.classList.add('ready');
  }
}

function startSelectedThemes(){
  if(selectedThemes.size===0) return;
  const qs=getThemedQuestions().filter(q=>[...selectedThemes].includes(q.theme));
  launchQuiz(qs.sort(()=>Math.random()-0.5));
}

// Lance un quiz sur un thème (ou 'all') de la matière active (meca ou pneu)
function startQuizThemed(theme){
  const SRC=getThemedQuestions();
  const qs=(theme==='all'?[...SRC]:SRC.filter(q=>q.theme===theme)).sort(()=>Math.random()-0.5);
  launchQuiz(qs);
}
// Alias rétro-compatible
function startQuizMeca(theme){ startQuizThemed(theme); }

// ===================== THERMO EXAM SELECT =====================
function showExamSelect(){
  document.getElementById('modeSelectPane').style.display='none';
  document.getElementById('examSelectPane').style.display='block';
  const exams=[
    {id:'juin2020',label:'Juin 2020',count:QUESTIONS_THERMO.filter(q=>q.exam==='juin2020').length},
    {id:'jv2025',label:'Janvier 2025',count:QUESTIONS_THERMO.filter(q=>q.exam==='jv2025').length},
    {id:'avril2026',label:'Avril 2026',count:QUESTIONS_THERMO.filter(q=>q.exam==='avril2026').length},
    {id:'jv2026',label:'Janvier 2026',count:QUESTIONS_THERMO.filter(q=>q.exam==='jv2026').length},
  ];
  document.getElementById('examGrid').innerHTML=exams.map(e=>`
    <div class="exam-card" onclick="startQuizThermo('${e.id}')">
      <div class="exam-year">${e.label}</div>
      <div class="exam-label">Partie Théorie</div>
      <div class="exam-count">${e.count} question${e.count>1?'s':''}</div>
    </div>`).join('');
}

function startQuizThermo(exam){
  const qs=(exam==='all'?[...QUESTIONS_THERMO]:QUESTIONS_THERMO.filter(q=>q.exam===exam)).sort(()=>Math.random()-0.5);
  launchQuiz(qs);
}

// ===================== QUIZ ENGINE =====================
function launchQuiz(qs){
  currentQuestions=qs; currentIndex=0; streak=0; sessionCoins=0; answered=false;
  document.getElementById('themeSelectPane').style.display='none';
  document.getElementById('examSelectPane').style.display='none';
  document.getElementById('modeSelectPane').style.display='none';
  document.getElementById('quizContent').style.display='block';
  document.getElementById('resultScreen').style.display='none';
  updateCoinDisplay();
  showQuestion();
}

function getDiffTime(){
  const times = (SUBJECT_META[currentSubject]||SUBJECT_META.meca).times;
  return times[difficulty]||0;
}

function setDiff(d,btn){
  difficulty=d;
  document.querySelectorAll('.diff-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
}

function startTimer(){
  clearInterval(timerInterval);
  const secs=getDiffTime();
  const circle=document.getElementById('timerCircle');
  if(!secs){circle.classList.add('hidden');return;}
  circle.classList.remove('hidden','warning','danger');
  timerSeconds=secs; circle.textContent=timerSeconds;
  timerInterval=setInterval(()=>{
    timerSeconds--;
    circle.textContent=timerSeconds;
    if(timerSeconds<=5){circle.classList.add('danger');circle.classList.remove('warning');}
    else if(timerSeconds<=Math.floor(getDiffTime()*0.35)){circle.classList.add('warning');}
    if(timerSeconds<=0){clearInterval(timerInterval);timeOut();}
  },1000);
}

function stopTimer(){clearInterval(timerInterval);}

function timeOut(){
  if(answered) return;
  answered=true; streak=0; updateStreakBadge(); statsData.answered++; saveAll();
  if(currentMode==='mcq'){
    const good=currentQuestions[currentIndex].a;
    document.querySelectorAll('#mcqOptions .option-btn').forEach(b=>{b.disabled=true;if(b.lastElementChild.textContent===good)b.classList.add('correct');});
    showWarn('mcqOptions');
    document.getElementById('mcqNext').classList.add('show');
  } else if(currentMode==='flashcard'){
    document.getElementById('fcAnswer').classList.add('show');
    showWarn('fcAnswer');
    document.getElementById('fcHint').style.display='none';
    document.getElementById('fcActions').style.display='flex';
  } else if(currentMode==='blank'){
    submitBlank();
  } else if(currentMode==='open'){
    submitOpen();
  }
}

function updateStreakBadge(){
  const badge=document.getElementById('streakBadge');
  const fire=document.getElementById('streakFire');
  const disp=document.getElementById('streakDisplay');
  const mult=getMultiplier();
  disp.textContent=mult===1?'1':mult+'';
  badge.classList.remove('hot','fire');
  fire.classList.remove('animate');
  void fire.offsetWidth;
  if(streak>=7)badge.classList.add('fire');
  else if(streak>=4)badge.classList.add('hot');
  if(streak>0)fire.classList.add('animate');
}

function showQuestion(){
  answered=false; selfGradeDone=false;
  if(currentIndex>=currentQuestions.length){showResult();return;}
  const q=currentQuestions[currentIndex];
  const total=currentQuestions.length;
  document.getElementById('qNum').textContent=currentIndex+1;
  document.getElementById('qTotal').textContent=total;
  document.getElementById('progressFill').style.width=(currentIndex/total*100)+'%';
  updateStreakBadge();
  document.getElementById('flashcardMode').style.display='none';
  document.getElementById('mcqMode').style.display='none';
  document.getElementById('blankMode').style.display='none';
  document.getElementById('openMode').style.display='none';
  document.getElementById('resultScreen').style.display='none';
  setBadge(q.subject);
  if(currentMode==='flashcard') showFlashcard(q);
  else if(currentMode==='mcq') showMCQ(q);
  else if(currentMode==='blank') showBlank(q);
  else showOpen(q);
  startTimer();
}

function setBadge(subj){
  const meta=SUBJECT_META[subj]||SUBJECT_META.meca;
  ['fcBadge','mcqBadge','blankBadge','openBadge'].forEach(id=>{
    const el=document.getElementById(id);
    if(el){
      el.className='subject-badge '+meta.badge;
      el.textContent=meta.icon+' '+meta.label;
    }
  });
}

// Encadré « ta synthèse disait… » affiché avec la correction
function showWarn(anchorId){
  const q=currentQuestions[currentIndex];
  const anchor=document.getElementById(anchorId);
  if(!q||!q.warn||!anchor||anchor.querySelector('.warn-box')) return;
  const box=document.createElement('div');
  box.className='warn-box';
  box.textContent='⚠️ '+q.warn;
  anchor.appendChild(box);
}

// ===================== FLASHCARD =====================
function showFlashcard(q){
  document.getElementById('flashcardMode').style.display='block';
  document.getElementById('fcTheme').textContent=q.theme+(q.examLabel?' — '+q.examLabel:'');
  document.getElementById('fcQuestion').textContent=q.q;
  document.getElementById('fcAnswer').textContent=q.a;
  document.getElementById('fcAnswer').classList.remove('show');
  document.getElementById('fcHint').style.display='block';
  document.getElementById('fcActions').style.display='none';
  // Bouton "À moitié" (crédit partiel) seulement en Pneumatique
  document.getElementById('fcPartialBtn').style.display=PARTIAL_SUBJECTS.includes(currentSubject)?'block':'none';
}

function revealFlashcard(){
  if(document.getElementById('fcAnswer').classList.contains('show')) return;
  stopTimer();
  document.getElementById('fcAnswer').classList.add('show');
  showWarn('fcAnswer');
  document.getElementById('fcHint').style.display='none';
  document.getElementById('fcActions').style.display='flex';
}

function flashcardGrade(level){
  if(answered) return;
  answered=true; statsData.answered++;
  if(PARTIAL_SUBJECTS.includes(currentSubject)){
    applyGrade(level); // +15 / +8 / +0
  } else {
    // Méca / Thermo : comportement d'origine (binaire, +10 sur "Je savais")
    if(level==='bon'){streak++;statsData.correct++;addCoins(Math.round(10*getMultiplier()));}
    else{streak=0;}
    saveAll();
  }
  setTimeout(()=>{currentIndex++;showQuestion();},500);
}

// ===================== MCQ =====================
function showMCQ(q){
  document.getElementById('mcqMode').style.display='block';
  document.getElementById('mcqTheme').textContent=q.theme+(q.examLabel?' — '+q.examLabel:'');
  document.getElementById('mcqQuestion').textContent=q.q;
  document.getElementById('mcqNext').classList.remove('show');
  const wrongs=(q.wrong||[]).sort(()=>Math.random()-0.5).slice(0,3);
  const options=[{text:q.a,correct:true},...wrongs.map(w=>({text:w,correct:false}))].sort(()=>Math.random()-0.5);
  const letters=['A','B','C','D'];
  const grid=document.getElementById('mcqOptions');
  grid.innerHTML='';
  options.forEach((opt,i)=>{
    const btn=document.createElement('button');
    btn.className='option-btn';
    btn.innerHTML=`<span class="option-letter">${letters[i]}</span><span>${opt.text}</span>`;
    btn.onclick=()=>selectMCQ(btn,opt.correct,options,grid);
    grid.appendChild(btn);
  });
}

function selectMCQ(btn,correct,options,grid){
  if(answered) return;
  answered=true; stopTimer(); statsData.answered++;
  const allBtns=grid.querySelectorAll('.option-btn');
  allBtns.forEach((b,i)=>{b.disabled=true;if(options[i].correct)b.classList.add('correct');});
  btn.classList.add(correct?'correct':'wrong');
  if(PARTIAL_SUBJECTS.includes(currentSubject)){
    applyGrade(correct?'bon':'rate'); // QCM juste = Bon (+15), faux = Raté
  } else {
    if(correct){streak++;statsData.correct++;addCoins(Math.round(10*getMultiplier()));}
    else{streak=0;}
    saveAll();
  }
  showWarn('mcqOptions');
  document.getElementById('mcqNext').classList.add('show');
}

function nextQuestion(){currentIndex++;showQuestion();}

// ===================== MOTS-CLÉS DES TEXTES À TROUS =====================
const BLANK_KEYS = {"1":["essieu rigide","pont moteur","séparé","parallélisme","masses non suspendues"],"2":["parasite","avant-arrière","verticaux","guidage longitudinal","braquages induits"],"3":["coaxial","compact","tractions","séparément","bras inférieur"],"4":["extérieur","sous-virage","sécuritaire","TOE-OUT","survirage"],"5":["extérieur","dissymétrique","moment","contre-braquage","sécurité passive"],"6":["distance","essieux","stabilité longitudinale","rayon de braquage","masses"],"7":["torsion","flexion latérale","parallélisme","CIR","braquages induits"],"8":["involontaire","direction","silentblocs","charge latérale","sous-virage"],"9":["azote","piston flottant","cavitation","refroidissement","concentrique","robuste"],"10":["forces","axe","latérales"],"11":["nausées","lésions vertébrales","fréquence","usage"],"12":["opposés","roulis","parallèles","durcir","verticale"],"13":["vérins hydrauliques","diagonales","rétracte","horizontale","rigide"],"14":["masse","raideur","diminue"],"15":["compression","détente","cinétique","chaleur","orifices","rebond"],"16":["soupape secondaire","ouverte","doux","fermée","ferme","électronique"],"17":["confort","sécurité","contact","freinage","inclinaison"],"18":["souple","confort","raidit","charge","tenue de route"],"19":["fictif","pivote","roulis","géométrie","stabilité"],"20":["caoutchouc-métal","élastiques","articulation","vibrations","braquages élastiques"],"21":["biellettes latérales","levier central","guidage latéral","vertical","linéaire"],"22":["5 tirants","indépendamment","carrossage","chasse","sophistiquée"],"23":["ressorts","roues","freins","moyeu","adhérence","tenue de route"],"24":["auto-bloquant","axiales","satellites","planétaires","embrayages multidisques","blocage"],"25":["désaccouplés","remorqué","lubrifiant","remorquage"],"26":["pompe à huile","différence de vitesse","pression","embrayage multidisques","électrovanne RCO"],"27":["train AR","lent","efforts"],"28":["4:1","couple","différentiel central","verrouillage"],"29":["asymétrique","40%","60%","conique","axiales"],"30":["Délestage","freine","extérieure","intérieure","trajectoire","décélérer"],"31":["proportionnel","carré","régime","ralenti","embrayage"],"32":["clé","contact","pédale de frein","enfoncée","intempestifs"],"33":["puissance","chaleur","turbine","maximum","nulle"],"34":["impulseur","turbine","glissement","100%","torsion","irrégularités"],"35":["rétrogradage","inférieur","potentiel moteur","couple"],"36":["consommation","lock-up","stabilisée","programme","pente"],"37":["couronne","planétaire","3","démultiplication"],"38":["arbre primaire 1","intérieur"],"39":["impossibilité","pair","impair","couple","craquement"],"40":["calculateur","électrohydraulique","étanche","pression","usure","calculateur moteur"],"41":["impairs","pairs","présélectionnée","instantané","couple"],"42":["cisaillement","rendement","économie","thermique","surchauffe"],"43":["rotor","aimants permanents","stator","électroaimants","usure","fiabilité"],"101":["non contrôlées","différentes","normale","combustions"],"102":["Auto-inflammation","gaz frais","front de flamme","PENDANT","métallique"],"103":["AVANT","étincelle","point chaud","précoce","pression"],"104":["poursuit","coupure","points chauds","résiduels"],"105":["auto-inflammation","cliquetis","rendement","performances"],"106":["non-instantanéité","combustion","instantanée","temps"],"107":["parois","chambre de combustion","combustion","détente","thermiques"],"108":["prématurée","échappement","segmentation","pompage","frottements","augmentent"],"109":["heptane","iso-octane","monocylindre","pourcentage","inflammabilité"],"110":["67%"],"111":["degrés de liberté","translation","rotation","oscillation","énergie"],"112":["pompage","soupapes","Non-instantanéité","combustion","admission"],"113":["segmentation","diminuent","température","frottements","augmentent"],"114":["auto-inflammation","AVANT","étincelle","Point chaud","dépôts de suie","comprimés"],"115":["pression","température","piston","joint de culasse","fonte","casse moteur"],"116":["indice d'octane","Bougie","indice thermique","richesse","avance à l'allumage"],"117":["cp et cv","température","dissociation","expansion","constantes"],"118":["richesse","humidité","recirculation","carburant"],"119":["attractives","d⁻⁷","interdistance","molécules"],"120":["répulsives","d⁻¹³","interdistance","molécules"],"121":["auto-inflammation","AVANT","étincelle","Point chaud","dépôts de suie","comprimés"],"122":["pression","température","piston","joint de culasse","fonte","casse moteur"],"123":["indice d'octane","Bougie","indice thermique","richesse","avance à l'allumage"],"124":["cp et cv","température","dissociation","expansion"],"125":["richesse","humidité","recirculation","carburant"],"126":["attractives","d⁻⁷","interdistance","molécules"],"127":["répulsives","d⁻¹³","interdistance","molécules"],"201":["exothermique","Complète","suie","rendement","stable","fumée"],"202":["80","pourcentage","iso-octane"],"203":["interaction","volumes propres","négligeables","basse pression","température modérée"],"301":["identité","recopie","inverseur","complément","inverse"],"302":["TOUTES","AU MOINS UNE","a.b","a+b"],"303":["DIFFÉRENTES","identiques","différence","a.b̄"],"304":["inverseur","universelles","NAND","NOR"],"305":["recopie","inhibition","active","forcée","interdit"],"306":["complément","produit","somme","compléments"],"307":["simplifier","Gray","bit","adjacentes","2ⁿ","changent"],"308":["somme de produits","produit de sommes","ET","OU"],"309":["b̄.c̄.d","minterme","1101","a.d̄"],"310":["DISJONCTIVE","termes","variables","0"],"311":["De Morgan","a + b","b+b̄"],"312":["Idempotence","complémentarité","absorption","distributivité","De Morgan","factorise"],"313":["humidité","refroidi","condense","corrosion","gel","lubrifiants"],"314":["température","constant","pression","volume","augmente"],"315":["volume","température absolue","pression","constante","Boyle"],"316":["Isotherme","Adiabatique","Polytropique","chaleur","minimal","maximal"],"317":["impuretés","eau","purge","distributeurs","vérins"],"318":["abaisse","stable","débit","constante","manomètre"],"319":["brouillard","huile","usure","Filtre","Régulateur","Lubrificateur"],"320":["ressort de rappel","DEUX","orifices","un sens"],"321":["pression effective","surface","alésage","annulaire","rendement","frottements"],"322":["course","atmosphériques","compression","cycles","débit"],"323":["dirige","actionneur","orifices","positions","double effet"],"324":["Assécher","compresseur","condensation","freinage","corrosion"],"325":["compresseur","Drain","régulation","Échappement","réservoirs","régénération"],"326":["déshydratant","condensat","drainage","régénère","protection","14,3"],"327":["compresseur","réservoirs","distributeur","cylindres","double","dessicateur"],"328":["ressort","pression","desserré","SERRE","positive"],"329":["sécurité","indépendants","fuite","opérationnel","anti-retour"],"401":["travailleur","rémunération","travail déterminé","autorité","employeur"],"402":["travail","rémunération","subordination","autorité"],"403":["partie","droits","obligations"],"404":["ordres","vérifier","exécutés","pouvoir"],"405":["CDI","consentements","CDD","temps partiel","clauses"],"406":["durée indéterminée","CDI","censé"],"407":["identité","domicile","nature du travail","horaire","rémunération","commission paritaire","extra-légaux"],"408":["écrit","preuve","nécessaire"],"409":["travailleur","toute voie de droit","employeur","bénéficie"],"410":["soin","probité","conscience","ordres","sécurité","restituer"],"411":["Faire travailler","sécurité","santé","premiers secours","rémunération","fiche de paie"],"412":["espèces","nature","fixe","variable"],"413":["nullité"],"414":["concurrence","employeur","après la fin","écrite"],"415":["similaires","concurrent","connaissances","quittée"],"416":["rembourser","formation","quitte","date","écrite"],"417":["supprimé","2014","étudiant","intérim"],"418":["3 jours","deux parties","préavis","indemnité"],"419":["semaine","employés","aucun","ouvriers"],"420":["existe","effets","suspendus","temporairement"],"421":["maternité","maladie","accident du travail","vacances annuelles","professionnelle"],"422":["accord","inexécution","force majeure"],"423":["Temporaire","suspendu","Définitif","dissous"],"424":["lundi","semaine","notifié"],"425":["Vacances annuelles","maternité","incapacité","intempéries","détention préventive","crédit-temps"],"426":["immédiatement","définitivement","impossible","collaboration","confiance"],"427":["3 jours","ouvrables","connaissance","faute"],"428":["chômage","démission","droit au rebond","10 ans"],"429":["enceinte","syndical","personnel","conseil d'entreprise","CPPT"],"430":["services","employeur","opérateur spécialisé","licencié"],"431":["travailleurs","employeurs","représentants"],"432":["conventions collectives","négocier","essentiels","rémunérations minimales"],"433":["accord écrit","syndicales","patronales","employeurs"],"434":["national","Conseil national du travail","secteur","commission paritaire","entreprise"]};
let currentBlank=null;
const lastPick={};
const escHtml=t=>String(t).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
const keyRegex=k=>new RegExp('(?<![\\p{L}\\p{N}])'+k.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')+'(?![\\p{L}\\p{N}\\u0300-\\u036f])','gu');
const shuffle=a=>{a=[...a];for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}return a;};

// Choisit d'autres mots importants de la réponse à chaque passage
function makeBlank(q){
  const all=(BLANK_KEYS[q.id]||[]).filter(k=>keyRegex(k).test(q.a));
  if(!all.length) return q.blanks&&q.blanks[0]?q.blanks[0]:null;
  const hidden=all.filter(k=>!q.q.toLowerCase().includes(k.toLowerCase()));
  const pool=hidden.length>=2?hidden:all;
  const n=Math.min(pool.length, pool.length>=5?3:2);
  let pick, tries=0;
  do{ pick=shuffle(pool).slice(0,n); tries++; }
  while(tries<20 && pool.length>n && [...pick].sort().join('|')===lastPick[q.id]);
  lastPick[q.id]=[...pick].sort().join('|');
  // repère les emplacements (sans chevauchement), dans l'ordre du texte
  const spots=[];
  [...pick].sort((a,b)=>b.length-a.length).forEach(k=>{
    for(const m of q.a.matchAll(keyRegex(k))){
      const start=m.index,end=start+k.length;
      if(!spots.some(x=>start<x.end&&end>x.start)) spots.push({start,end,word:k});
    }
  });
  spots.sort((a,b)=>a.start-b.start);
  let text='',pos=0;
  spots.forEach(x=>{text+=q.a.slice(pos,x.start)+'___';pos=x.end;});
  text+=q.a.slice(pos);
  // mots pièges : mots-clés du même thème, absents de cette réponse
  const source=[...QUESTIONS_MECA,...QUESTIONS_THERMO,...QUESTIONS_PNEU,...QUESTIONS_LEGIS];
  const others=source.filter(o=>o.id!==q.id&&o.subject===q.subject).sort((a,b)=>(b.theme===q.theme)-(a.theme===q.theme))
    .slice(0,8).flatMap(o=>BLANK_KEYS[o.id]||[]).filter(k=>!q.a.toLowerCase().includes(k.toLowerCase()));
  const answers=spots.map(x=>x.word);
  return {text,answers,words:[...answers,...shuffle([...new Set(others)]).slice(0,3)]};
}

// ===================== FILL IN THE BLANK =====================
function setBlankMode(mode){
  blankSubMode=mode;
  document.getElementById('blankTabChoix').classList.toggle('active',mode==='choix');
  document.getElementById('blankTabSaisie').classList.toggle('active',mode==='saisie');
  const q=currentQuestions[currentIndex];
  if(q) renderBlankQuestion(q);
}

function showBlank(q){
  document.getElementById('blankMode').style.display='block';
  document.getElementById('blankTheme').textContent=q.theme+(q.examLabel?' — '+q.examLabel:'');
  document.getElementById('blankReveal').classList.remove('show');
  document.querySelectorAll('#blankReveal .warn-box').forEach(e=>e.remove());
  document.getElementById('blankNext').classList.remove('show');
  document.getElementById('blankSubmit').style.display='block';
  currentBlank=makeBlank(q);
  selectedBlankIdx=-1;
  renderBlankQuestion(q);
}

function renderBlankQuestion(q){
  const blankData=currentBlank;
  const area=document.getElementById('blankQuestionArea');
  const wordBank=document.getElementById('blankWordBank');
  const title=`<div class="question-text">${escHtml(q.q)}</div>`;
  if(!blankData){ area.innerHTML=title; wordBank.innerHTML=''; return; }
  currentBlankAnswers=blankData.answers;
  const choix=blankSubMode==='choix';
  let idx=0;
  const html=escHtml(blankData.text).replace(/___/g,()=>{
    const i=idx++;
    const width=Math.max(8,blankData.answers[i].length+2);
    return `<input class="blank-input" data-idx="${i}" id="blankIn${i}" placeholder="..." style="width:${width}ch;max-width:100%;${choix?'cursor:pointer;':''}" ${choix?`readonly onclick="fillFromBank(${i},this)"`:''}>`;
  });
  area.innerHTML=title+`<div class="blank-question" style="white-space:pre-line;">${html}</div>`;
  wordBank.innerHTML=choix
    ? shuffle(blankData.words).map(w=>`<div class="word-chip" data-word="${escHtml(w)}" onclick="pickWord(this.dataset.word,this)">${escHtml(w)}</div>`).join('')
    : `<div class="blank-hint">💡 ${blankData.answers.length} mot(s) ou groupe(s) de mots à écrire</div>`;
}

let selectedBlankIdx=-1;
function fillFromBank(idx,input){
  selectedBlankIdx=idx;
  document.querySelectorAll('.blank-input').forEach(i=>i.style.borderBottomColor='var(--accent)');
  input.style.borderBottomColor='var(--accent2)';
}

function pickWord(word,chip){
  if(chip.classList.contains('used')) return;
  if(blankSubMode==='choix'){
    // Find first empty input
    const inputs=document.querySelectorAll('.blank-input');
    let placed=false;
    if(selectedBlankIdx>=0){
      const target=document.getElementById('blankIn'+selectedBlankIdx);
      if(target && !target.value){target.value=word;chip.classList.add('used');placed=true;}
      selectedBlankIdx=-1;
    }
    if(!placed){
      for(const inp of inputs){if(!inp.value){inp.value=word;chip.classList.add('used');placed=true;break;}}
    }
  }
}

function submitBlank(){
  if(answered) return;
  answered=true; stopTimer();
  const q=currentQuestions[currentIndex];
  const blankData=currentBlank;
  document.getElementById('blankSubmit').style.display='none';
  if(!blankData){
    document.getElementById('blankReveal').classList.add('show');
    document.getElementById('blankFullAnswer').textContent=q.a;
    document.getElementById('blankNext').classList.add('show');
    return;
  }
  const inputs=document.querySelectorAll('.blank-input');
  let correctCount=0;
  inputs.forEach((inp,i)=>{
    const userVal=inp.value.trim().toLowerCase();
    const correct=blankData.answers[i]?blankData.answers[i].toLowerCase():'';
    const isOk=userVal===correct || correct.includes(userVal) && userVal.length>2;
    inp.classList.add(isOk?'correct-fill':'wrong-fill');
    inp.disabled=true;
    if(!isOk) inp.value=(inp.value||'?')+' → '+blankData.answers[i];
    if(isOk) correctCount++;
  });
  statsData.answered++;
  if(PARTIAL_SUBJECTS.includes(currentSubject)){
    const lvl = correctCount===blankData.answers.length ? 'bon' : (correctCount>0 ? 'partiel' : 'rate');
    applyGrade(lvl); // ex. 2/4 → Partiel (+8)
  } else {
    if(correctCount===blankData.answers.length){streak++;statsData.correct++;addCoins(Math.round(10*getMultiplier()));}
    else if(correctCount>0){addCoins(Math.round(5*getMultiplier()));}
    else{streak=0;}
    saveAll();
  }
  document.getElementById('blankReveal').classList.add('show');
  document.getElementById('blankFullAnswer').textContent=q.a;
  showWarn('blankReveal');
  document.getElementById('blankNext').classList.add('show');
  if(blankSubMode==='choix'){document.querySelectorAll('.word-chip').forEach(c=>c.style.pointerEvents='none');}
}

// ===================== OPEN QUESTION =====================
function showOpen(q){
  document.getElementById('openMode').style.display='block';
  document.getElementById('openTheme').textContent=q.theme+(q.examLabel?' — '+q.examLabel:'');
  document.getElementById('openQuestion').textContent=q.q;
  document.getElementById('openInput').value='';
  document.getElementById('openInput').disabled=false;
  document.getElementById('openSubmit').style.display='block';
  document.getElementById('aiAnalysis').style.display='none';
  document.getElementById('openReveal').classList.remove('show');
  document.querySelectorAll('#openReveal .warn-box').forEach(e=>e.remove());
  document.getElementById('selfGrade').classList.remove('show');
  document.getElementById('openNext').classList.remove('show');
  document.getElementById('openAnswer').textContent=q.profCorrection||q.a;
}

async function submitOpen(){
  if(answered) return;
  answered=true; stopTimer();
  const q=currentQuestions[currentIndex];
  const userAnswer=document.getElementById('openInput').value.trim();
  document.getElementById('openInput').disabled=true;
  document.getElementById('openSubmit').style.display='none';
  statsData.answered++;

  // Show AI analysis
  const aiDiv=document.getElementById('aiAnalysis');
  aiDiv.style.display='block';
  aiDiv.innerHTML=`<div class="ai-loading"><div class="ai-dot"></div><div class="ai-dot"></div><div class="ai-dot"></div><span style="color:var(--text-dim);font-size:0.85rem;">Analyse de ta réponse en cours...</span></div>`;

  try {
    const subjLabel = (SUBJECT_META[currentSubject]||SUBJECT_META.meca).label;
    const prompt=`Tu es un professeur de ${subjLabel} automobile (Auto Bloc 2, HEL-ISET Belgique). 
Un étudiant a répondu à cette question d'examen.

Question : "${q.q}"

Réponse correcte du prof : "${q.profCorrection||q.a}"

Réponse de l'étudiant : "${userAnswer||'(pas de réponse)'}"

Analyse la réponse de l'étudiant en français. Sois concis (max 5 lignes). Indique :
1. Les points positifs de sa réponse (ce qu'il a bien compris)
2. Ce qui manque ou est imprécis
3. Un conseil court pour améliorer

Format ta réponse avec des emojis pour rendre ça lisible. Sois encourageant mais précis.`;

    const response=await fetch("https://api.anthropic.com/v1/messages",{
      method:"POST",
      headers:{"Content-Type":"application/json"},
      body:JSON.stringify({
        model:"claude-sonnet-4-20250514",
        max_tokens:400,
        messages:[{role:"user",content:prompt}]
      })
    });
    const data=await response.json();
    const aiText=data.content&&data.content[0]?data.content[0].text:"Analyse indisponible.";
    aiDiv.innerHTML=`
      <div style="font-size:0.72rem;text-transform:uppercase;letter-spacing:1px;color:var(--accent2);margin-bottom:0.6rem;font-weight:700;">🤖 Analyse IA de ta réponse</div>
      <div style="font-size:0.88rem;line-height:1.7;color:var(--text);">${aiText.replace(/\n/g,'<br>')}</div>`;
  } catch(e){
    aiDiv.innerHTML=`<div style="color:var(--text-dim);font-size:0.85rem;">Analyse IA indisponible. Compare avec la correction du prof ci-dessous.</div>`;
  }

  document.getElementById('openReveal').classList.add('show');
  showWarn('openReveal');
  document.getElementById('selfGrade').classList.add('show');
}

function selfGrade(grade){
  if(selfGradeDone) return;
  selfGradeDone=true;
  document.querySelectorAll('.grade-btn').forEach(b=>b.style.opacity='0.4');
  event.target.closest('.grade-btn').style.opacity='1';
  if(grade==='bon'){streak++;statsData.correct++;addCoins(Math.round(15*getMultiplier()));}
  else if(grade==='partiel'){addCoins(Math.round(8*getMultiplier()));}
  else{streak=0;}
  updateStreakBadge();
  saveAll();
  document.getElementById('openNext').classList.add('show');
}

// ===================== RESULT =====================
function goBackToMenu(){
  stopTimer();
  if(currentIndex>0){showResult();}
  else{showSubjectSelect();}
}

function showResult(){
  stopTimer();
  ['flashcardMode','mcqMode','blankMode','openMode'].forEach(id=>document.getElementById(id).style.display='none');
  document.getElementById('resultScreen').style.display='block';
  const total=currentQuestions.length;
  const pct=total>0?Math.round(statsData.correct/Math.max(currentIndex,1)*100):0;
  document.getElementById('resultScore').textContent=`${statsData.correct}/${currentIndex}`;
  document.getElementById('resultMsg').textContent=pct>=80?'🔥 Excellent !':pct>=60?'👍 Bon travail !':'📖 Continue à réviser !';
  document.getElementById('resultCoins').textContent=`+${sessionCoins} 🪙 cette session`;
  updateStats();

  // Reset pour le bouton menu
  document.getElementById('resultScreen').querySelector('.btn-restart').onclick=()=>{
    document.getElementById('quizContent').style.display='none';
    showSubjectSelect();
  };
}

// ===================== CAISSES =====================
function renderCaisses(){
  const el=document.getElementById('coinsForCases');
  if(el) el.textContent=coins;
  const caisses=[
    {type:'f1',label:'F1 & Pilotes',icon:'🏎️',desc:'Pilotes légendaires et monoplaces de F1',cls:'caisse-car'},
    {type:'rallye',label:'Rallye & WRC',icon:'🚗',desc:'Pilotes de rallye, voitures WRC et épreuves mythiques',cls:'caisse-rallye'},
    {type:'endurance',label:'Endurance & GT',icon:'🏁',desc:'Voitures de légende, circuits et pilotes d\'endurance',cls:'caisse-pilote'},
    {type:'circuits',label:'Circuits',icon:'🛣️',desc:'Les tracés mythiques du monde entier',cls:'caisse-circuit'},
    {type:'all',label:'Caisse Ultime',icon:'💎',desc:'Mix de tout avec raretés boostées',cls:'caisse-legend'},
  ];
  document.getElementById('caissesGrid').innerHTML=caisses.map(c=>`
    <div class="caisse-card ${c.cls} ${coins<CASE_PRICE?'cant-afford':''}" onclick="openCase('${c.type}')">
      <span class="caisse-icon">${c.icon}</span>
      <div class="caisse-name">${c.label}</div>
      <div class="caisse-desc">${c.desc}</div>
      <div class="caisse-price">🪙 ${CASE_PRICE}</div>
    </div>`).join('');
}

function getRandomItem(type){
  const roll=Math.random()*100;
  let rarity;
  if(type==='all'){rarity=roll<8?'legendary':roll<22?'epic':roll<52?'rare':'common';}
  else{rarity=roll<5?'legendary':roll<15?'epic':roll<40?'rare':'common';}
  let pool=type==='all'?ALL_ITEMS:ITEMS[type]||ALL_ITEMS;
  const byRarity=pool.filter(i=>i.rarity===rarity);
  const src=byRarity.length>0?byRarity:pool;
  return{...src[Math.floor(Math.random()*src.length)],rarity};
}

function openCase(type){
  if(coins<CASE_PRICE) return;
  coins-=CASE_PRICE; updateCoinDisplay();
  const winner=getRandomItem(type);
  const pool=type==='all'?ALL_ITEMS:ITEMS[type]||ALL_ITEMS;
  const WINNER_IDX=50;
  const reelItems=[];
  for(let i=0;i<60;i++) reelItems.push(pool[Math.floor(Math.random()*pool.length)]);
  reelItems[WINNER_IDX]=winner;
  const overlay=document.getElementById('caseOpening');
  const reel=document.getElementById('caseReel');
  const titles={f1:'CAISSE F1',rallye:'CAISSE RALLYE',endurance:'CAISSE ENDURANCE',circuits:'CAISSE CIRCUITS',all:'CAISSE ULTIME'};
  document.getElementById('caseOpenTitle').textContent=titles[type]||'OUVERTURE';
  const ITEM_W=138;
  reel.innerHTML=reelItems.map((item,idx)=>`
    <div class="case-item ${item.rarity}" data-index="${idx}">
      <span>${item.emoji}</span>
      <div class="case-item-name">${item.name}</div>
      <div class="case-item-rarity">${item.rarity}</div>
    </div>`).join('');
  overlay.classList.add('show');
  requestAnimationFrame(()=>requestAnimationFrame(()=>{
    const wrapWidth=document.querySelector('.case-reel-wrap').offsetWidth;
    const targetPos=-(WINNER_IDX*ITEM_W+ITEM_W/2-wrapWidth/2);
    reel.style.transition='none';
    reel.style.transform='translateX(0px)';
    setTimeout(()=>{
      reel.style.transition='transform 7s cubic-bezier(0.03,0.98,0.22,1)';
      reel.style.transform=`translateX(${targetPos}px)`;
      setTimeout(()=>{
        overlay.classList.remove('show');
        collection.push(winner);
        saveAll();
        showWin(winner);
      },7800);
    },100);
  }));
}

function showWin(item){
  document.getElementById('winEmoji').textContent=item.emoji;
  document.getElementById('winName').textContent=item.name;
  document.getElementById('winName').className=`win-name ${item.rarity}`;
  const rl={common:'Commun',rare:'Rare',epic:'Épique',legendary:'Légendaire'};
  document.getElementById('winRarity').textContent=rl[item.rarity]||item.rarity;
  document.getElementById('winRarity').className=`win-rarity ${item.rarity}`;
  document.getElementById('winClose').className=`win-close ${item.rarity}`;
  document.getElementById('winResult').classList.add('show');
  if(item.rarity==='epic'||item.rarity==='legendary'){
    const sparkle=document.getElementById('winSparkle');
    sparkle.innerHTML='';
    const color=item.rarity==='legendary'?'#e8b84b':'#a44be8';
    for(let i=0;i<24;i++){
      const s=document.createElement('div');
      s.className='sparkle';
      const size=Math.random()*12+5;
      s.style.cssText=`width:${size}px;height:${size}px;background:${color};left:${Math.random()*100}%;top:${Math.random()*100}%;--tx:${(Math.random()-0.5)*400}px;--ty:${(Math.random()-0.5)*400}px;animation-delay:${Math.random()*0.5}s;animation-duration:${1+Math.random()}s;`;
      sparkle.appendChild(s);
    }
  }
  updateStats();
}

function closeWin(){
  document.getElementById('winResult').classList.remove('show');
  document.getElementById('winSparkle').innerHTML='';
  renderCaisses();
}

// ===================== COLLECTION =====================
let currentCollectionMode='collection';
function setCollectionMode(mode,btn){
  currentCollectionMode=mode;
  document.querySelectorAll('#screen-collection > .filter-tabs .filter-tab').forEach(t=>t.classList.remove('active'));
  if(btn) btn.classList.add('active');
  document.getElementById('collectionView').style.display=mode==='collection'?'block':'none';
  document.getElementById('pokedexView').style.display=mode==='pokedex'?'block':'none';
  document.getElementById('sellView').style.display=mode==='sell'?'block':'none';
  if(mode==='collection') renderCollection('all',document.querySelector('#collectionView .filter-tab'));
  if(mode==='pokedex') renderPokedex('all',document.querySelector('#pokedexView .filter-tab'));
  if(mode==='sell') renderSell();
}

function renderCollection(filter,btn){
  document.querySelectorAll('#collectionView .filter-tab').forEach(t=>t.classList.remove('active'));
  if(btn) btn.classList.add('active');
  let items=[...collection];
  if(filter==='f1') items=items.filter(i=>ITEMS.f1.find(c=>c.name===i.name));
  else if(filter==='rallye') items=items.filter(i=>ITEMS.rallye.find(c=>c.name===i.name));
  else if(filter==='endurance') items=items.filter(i=>ITEMS.endurance.find(c=>c.name===i.name));
  else if(filter==='circuits') items=items.filter(i=>ITEMS.circuits.find(c=>c.name===i.name));
  else if(filter==='legendary') items=items.filter(i=>i.rarity==='legendary');
  const uniq=new Set(collection.map(i=>i.name));
  document.getElementById('collectionCount').textContent=`${uniq.size}/${ALL_ITEMS.length} cartes · ${collection.length} total`;
  const grid=document.getElementById('collectionGrid');
  if(items.length===0){grid.innerHTML=`<div class="empty-collection"><span>📦</span>Aucune carte ici.<br>Ouvre des caisses pour commencer !</div>`;return;}
  const grouped={};
  items.forEach(item=>{if(!grouped[item.name])grouped[item.name]={...item,count:0};grouped[item.name].count++;});
  const ro={legendary:0,epic:1,rare:2,common:3};
  const rl={common:'Commun',rare:'Rare',epic:'Épique',legendary:'Légendaire'};
  const sorted=Object.values(grouped).sort((a,b)=>ro[a.rarity]-ro[b.rarity]);
  grid.innerHTML=sorted.map(item=>`
    <div class="coll-item ${item.rarity}">
      <span class="coll-emoji">${item.emoji}</span>
      <div class="coll-name">${item.name}</div>
      <div class="coll-rarity ${item.rarity}">${rl[item.rarity]}</div>
      ${item.count>1?`<div class="coll-count">x${item.count}</div>`:''}
    </div>`).join('');
}

function filterCollection(filter,btn){renderCollection(filter,btn);}

function renderPokedex(filter,btn){
  document.querySelectorAll('#pokedexView .filter-tab').forEach(t=>t.classList.remove('active'));
  if(btn) btn.classList.add('active');
  const owned=new Set(collection.map(i=>i.name));
  let pool=filter==='f1'?ITEMS.f1:filter==='rallye'?ITEMS.rallye:filter==='endurance'?ITEMS.endurance:filter==='circuits'?ITEMS.circuits:ALL_ITEMS;
  const ro={legendary:0,epic:1,rare:2,common:3};
  const rl={common:'Commun',rare:'Rare',epic:'Épique',legendary:'Légendaire'};
  const statsEl=document.getElementById('pokedexStats');
  const totalOwned=new Set(collection.map(i=>i.name)).size;
  statsEl.innerHTML=`
    <div class="pokedex-stat"><div class="pokedex-stat-num">${totalOwned}/${ALL_ITEMS.length}</div><div class="pokedex-stat-label">Découvertes</div></div>
    <div class="pokedex-stat"><div class="pokedex-stat-num" style="color:var(--legendary)">${[...owned].filter(n=>ALL_ITEMS.find(i=>i.name===n&&i.rarity==='legendary')).length}/${ALL_ITEMS.filter(i=>i.rarity==='legendary').length}</div><div class="pokedex-stat-label">Légendaires</div></div>
    <div class="pokedex-stat"><div class="pokedex-stat-num" style="color:var(--epic)">${[...owned].filter(n=>ALL_ITEMS.find(i=>i.name===n&&i.rarity==='epic')).length}/${ALL_ITEMS.filter(i=>i.rarity==='epic').length}</div><div class="pokedex-stat-label">Épiques</div></div>
    <div class="pokedex-stat"><div class="pokedex-stat-num" style="color:var(--rare)">${[...owned].filter(n=>ALL_ITEMS.find(i=>i.name===n&&i.rarity==='rare')).length}/${ALL_ITEMS.filter(i=>i.rarity==='rare').length}</div><div class="pokedex-stat-label">Rares</div></div>`;
  const sorted=[...pool].sort((a,b)=>ro[a.rarity]-ro[b.rarity]);
  document.getElementById('pokedexGrid').innerHTML=sorted.map(item=>{
    const isOwned=owned.has(item.name);
    return `<div class="pdx-item ${item.rarity} ${isOwned?'':'locked'}">
      <span class="pdx-emoji">${item.emoji}</span>
      <div class="pdx-name">${isOwned?item.name:'???'}</div>
      <div class="pdx-rarity ${item.rarity}">${rl[item.rarity]}</div>
    </div>`;
  }).join('');
}

function filterPokedex(filter,btn){renderPokedex(filter,btn);}

function renderSell(){
  const grid=document.getElementById('sellGrid');
  const grouped={};
  collection.forEach(item=>{if(!grouped[item.name])grouped[item.name]={...item,count:0};grouped[item.name].count++;});
  const doubles=Object.values(grouped).filter(i=>i.count>1);
  const rl={common:'Commun',rare:'Rare',epic:'Épique',legendary:'Légendaire'};
  const ro={legendary:0,epic:1,rare:2,common:3};
  doubles.sort((a,b)=>ro[a.rarity]-ro[b.rarity]);
  if(doubles.length===0){grid.innerHTML=`<div class="empty-collection"><span>💰</span>Aucun double !<br>Continue d'ouvrir des caisses.</div>`;return;}
  grid.innerHTML=doubles.map(item=>{
    const price=SELL_PRICES[item.rarity];
    const sellCount=item.count-1;
    const total=price*sellCount;
    return `<div class="coll-item ${item.rarity}">
      <span class="coll-emoji">${item.emoji}</span>
      <div class="coll-name">${item.name}</div>
      <div class="coll-rarity ${item.rarity}">${rl[item.rarity]}</div>
      <div class="coll-count">x${item.count} (${sellCount} double${sellCount>1?'s':''})</div>
      <button class="sell-btn" onclick="sellOne('${item.name}')">Vendre 1 → ${price} 🪙</button>
      ${sellCount>1?`<button class="sell-btn" onclick="sellAll('${item.name}')" style="margin-top:3px;opacity:0.8;">Tout → ${total} 🪙</button>`:''}
    </div>`;
  }).join('');
}

function sellOne(name){
  const idx=collection.findIndex(i=>i.name===name);
  if(idx===-1||collection.filter(i=>i.name===name).length<2) return;
  const item=collection[idx];
  collection.splice(idx,1);
  coins+=SELL_PRICES[item.rarity]; sessionCoins+=SELL_PRICES[item.rarity];
  updateCoinDisplay(); showCoinToast(SELL_PRICES[item.rarity]); saveAll(); renderSell(); updateStats();
}

function sellAll(name){
  const items=collection.filter(i=>i.name===name);
  if(items.length<2) return;
  const toSell=items.length-1;
  const price=SELL_PRICES[items[0].rarity];
  for(let i=0;i<toSell;i++){collection.splice(collection.findIndex(i=>i.name===name),1);}
  const earned=price*toSell;
  coins+=earned; sessionCoins+=earned;
  updateCoinDisplay(); showCoinToast(earned); saveAll(); renderSell(); updateStats();
}

// ===================== SAUVEGARDE =====================
function exportSave(){
  const data={app:'autotech',coins,collection,stats:statsData};
  const link=document.createElement('a');
  link.href=URL.createObjectURL(new Blob([JSON.stringify(data)],{type:'application/json'}));
  link.download='autotech-sauvegarde-'+new Date().toISOString().slice(0,10)+'.json';
  link.click();
  setTimeout(()=>URL.revokeObjectURL(link.href),1000);
}

function importSave(input){
  const file=input.files[0];
  input.value='';
  if(!file) return;
  const reader=new FileReader();
  reader.onload=()=>{
    let data;
    try{ data=JSON.parse(reader.result); }catch(e){ alert("Ce fichier n'est pas une sauvegarde valide."); return; }
    const num=n=>Number.isInteger(n)&&n>=0;
    if(!data||data.app!=='autotech'||!num(data.coins)||!Array.isArray(data.collection)||!data.stats||!num(data.stats.answered)||!num(data.stats.correct)){
      alert("Ce fichier n'est pas une sauvegarde AutoTech."); return;
    }
    // Seules les cartes connues du jeu sont reprises
    const cards=data.collection.map(c=>ALL_ITEMS.find(i=>c&&i.name===c.name)).filter(Boolean).map(i=>({...i}));
    if(!confirm(`Remplacer ta progression actuelle par : ${data.coins} pièces et ${cards.length} cartes ?`)) return;
    coins=data.coins; collection=cards;
    statsData={answered:data.stats.answered,correct:data.stats.correct};
    updateCoinDisplay(); updateStats();
  };
  reader.readAsText(file);
}


// ===================== SONS (générés par le navigateur, aucun fichier) =====================
(function(){
  let ctx=null, muted=false;
  try{ muted=localStorage.getItem('atv2Mute')==='1'; }catch(e){}
  const soundBtn=document.getElementById('soundBtn');
  soundBtn.textContent=muted?'🔇':'🔊';
  soundBtn.addEventListener('click',()=>{
    muted=!muted; soundBtn.textContent=muted?'🔇':'🔊';
    try{ localStorage.setItem('atv2Mute',muted?'1':'0'); }catch(e){}
  });
  // une note : fréquence, départ (s), durée (s), forme d'onde, volume
  function tone(freq,start=0,dur=0.1,type='sine',vol=0.12){
    if(muted) return;
    try{
      ctx=ctx||new (window.AudioContext||window.webkitAudioContext)();
      if(ctx.state==='suspended') ctx.resume();
      const t=ctx.currentTime+start, o=ctx.createOscillator(), g=ctx.createGain();
      o.type=type; o.frequency.setValueAtTime(freq,t);
      g.gain.setValueAtTime(0.0001,t);
      g.gain.exponentialRampToValueAtTime(vol,t+0.01);
      g.gain.exponentialRampToValueAtTime(0.0001,t+dur);
      o.connect(g); g.connect(ctx.destination); o.start(t); o.stop(t+dur+0.02);
    }catch(e){}
  }
  const seq=(notes,step,dur,type,vol,delay=0)=>notes.forEach((f,i)=>tone(f,delay+i*step,dur,type,vol));
  const SFX={
    click:()=>tone(620,0,0.05,'triangle',0.08),
    tick:()=>tone(1150,0,0.03,'square',0.04),
    ok:()=>seq([660,990],0.09,0.16,'sine',0.14),
    half:()=>seq([550,620],0.09,0.14,'sine',0.1),
    ko:()=>seq([220,160],0.11,0.2,'sawtooth',0.07),
    open:()=>seq([200,300,450],0.07,0.14,'square',0.05),
    sell:()=>seq([1200,1600],0.07,0.12,'triangle',0.1),
    common:()=>seq([392,494],0.12,0.22,'triangle',0.12),
    rare:()=>seq([523,659,784],0.11,0.3,'triangle',0.14),
    epic:()=>{ seq([440,554,659,880],0.1,0.4,'square',0.07); seq([1760,2217],0.12,0.3,'sine',0.05,0.45); },
    legendary:()=>{
      seq([523,659,784,1047],0.13,0.35,'sawtooth',0.07);
      [523,659,784,1047].forEach(f=>tone(f,0.6,1.3,'triangle',0.09));
      seq([1568,2093,2637,3136,2637,3136],0.09,0.25,'sine',0.05,0.75);
    }
  };

  // clics
  document.addEventListener('click',e=>{
    if(e.target.closest('.option-btn,.grade-btn,#fcActions button,.sell-btn,.caisse-card')) return;
    if(e.target.closest('button,.mode-card,.theme-btn,.subject-card,.exam-card,.word-chip,.flashcard')) SFX.click();
  },true);

  // bonnes / mauvaises réponses : on ajoute le son aux fonctions existantes
  const wrap=(name,after)=>{
    const original=window[name];
    window[name]=function(...args){
      const before={answered,selfGradeDone};
      const result=original.apply(this,args);
      after(args,before);
      return result;
    };
  };
  wrap('selectMCQ',(args,was)=>{ if(!was.answered) args[1]?SFX.ok():SFX.ko(); });
  wrap('flashcardGrade',(args,was)=>{ if(!was.answered) ({bon:SFX.ok,partiel:SFX.half,rate:SFX.ko})[args[0]](); });
  wrap('selfGrade',(args,was)=>{ if(!was.selfGradeDone) ({bon:SFX.ok,partiel:SFX.half,rate:SFX.ko})[args[0]](); });
  wrap('submitBlank',(args,was)=>{
    if(was.answered) return;
    const bad=document.querySelectorAll('.wrong-fill').length, good=document.querySelectorAll('.correct-fill').length;
    if(good&&!bad) SFX.ok(); else if(good) SFX.half(); else if(bad) SFX.ko();
  });
  wrap('sellOne',()=>SFX.sell());
  wrap('sellAll',()=>SFX.sell());

  // caisse : un « tic » à chaque carte qui passe sous la ligne
  const openOriginal=window.openCase;
  window.openCase=function(type){
    if(coins<CASE_PRICE){ SFX.ko(); return; }
    openOriginal(type);
    SFX.open();
    const reel=document.getElementById('caseReel'), wrapEl=document.querySelector('.case-reel-wrap');
    const overlay=document.getElementById('caseOpening');
    let last=null;
    (function follow(){
      if(!overlay.classList.contains('show')) return;
      const tr=getComputedStyle(reel).transform;
      const x=tr==='none'?0:new DOMMatrixReadOnly(tr).m41;
      const idx=Math.floor((wrapEl.offsetWidth/2-x)/138);
      if(last!==null&&idx!==last) SFX.tick();
      last=idx;
      requestAnimationFrame(follow);
    })();
  };

  // carte gagnée : son et halo selon la rareté
  wrap('showWin',args=>{
    const panel=document.getElementById('winResult'), rarity=args[0].rarity;
    panel.classList.remove('r-common','r-rare','r-epic','r-legendary');
    panel.classList.add('r-'+rarity);
    SFX[rarity]();
  });
})();

// ===================== INIT =====================
updateCoinDisplay();
updateStats();
</script>
</body>
</html>
