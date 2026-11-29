# IssueSnap
 
**Snap it. Track it. See it fixed.**
 
🏆 Runner-up, Beginner's Track, Lean In Hacks 8.0 (IGDTUW), November 2026
 
IssueSnap is a concept for reporting civic problems (potholes, garbage, broken streetlights and more) with a photo and location, tracking each report step by step, and confirming when it is fixed. It includes an in-app assistant that tells citizens which office handles a problem, what to do next, and where their report stands.
 
Built by first-year BTech CSE students for Lean In Hacks, the Nexconn Build Challenge 2026 and the West Bengal Seva First Innovation Challenge.
 
## Live demo
 
https://ranit-sarkar.github.io/IssueSnap-prototype/
 
Tip: open it in one browser tab, on one device only (see "Known limits").
 
Demo video: https://youtu.be/DPcLnO_G0ok
 
## The problem
 
We surveyed 47 people (17-26 October 2026):
 
- 36 had never reported a civic problem. 25 of them did not know where to report, and 5 thought nothing would happen.
- 11 had reported. None of them got both a fix and an update.
- 34 of 47 link accidents to road problems.
  
## What the prototype shows
 
- Sign up and log in with a simulated OTP
- Report a problem: category, camera photo, GPS location, note
- Five-step tracker: Received, Sent to authority, Assigned, In progress, Resolved
- Office view to move a report forward, or decline a fake one
- Confirm the fix and earn reward points (a concept)
- English, Hindi and Bengali
  
- **IssueSnap Assistant**:
  - Answers in English, Hindi or Bengali
  - Explains which office handles a problem: National Highway (NHAI), state highway (PWD), city or town (municipal body), village (Gram Panchayat, BDO)
  - Looks up the municipal body for 10 cities
  - Explains how to escalate if nothing happens
  - Shows a 3-step picture of how a typical repair is done (illustrations, not photos)
  - Sends an in-app notification when the office changes the report status
    
## How the assistant uses Nexconn Chat
 
- The app uses the Nexconn Chat SDK (web). The citizen connects as one chat user (`citizen_demo`) and the assistant as another (`issuesnap_assistant`).
- Every message, and every status update from the office view, travels through Nexconn Chat as a message between the two users.
- The assistant is rule-based: keyword matching with prewritten replies in three languages. It does not use an AI model.
- The assistant runs in a hidden iframe inside the page, with its own SDK connection.
- The App Key and two demo user tokens are in `index.html` (a demo shortcut). The App Secret is never in this repository. A production version would issue per-user tokens from a server.
  
## Built with
 
HTML, CSS, JavaScript, Nexconn Chat SDK, GitHub Pages. The whole prototype is a single `index.html` file.
 
## Known limits
 
- This is a concept prototype. The OTP, office and report data are simulated. Nothing is sent to any real authority.
- Report data and photos stay in your browser. Only chat messages go through Nexconn.
- Both chat users are shared demo accounts, so only one active session works at a time.
- The assistant answers from public information and our field research, not live data. Office contacts and helplines must be verified before real use.
- Hindi and Bengali text still needs a native-speaker review.
- No office has agreed to use IssueSnap yet.
  
## Next steps
 
1. Per-user tokens issued by a server
2. A real database of reports
3. An office dashboard
4. An AI photo check and a free-text assistant
5. A mobile app
6. A one-ward pilot
   
## Version history
 
- **v1.0**: Prototype without assistant
- **v2.0**: Nexconn Chat assistant, notifications, repair pictures, general guidance for India
  
## Team NOTHINGX
 
Ranit Sarkar (lead), Sweety Dhibar, Kazi Wahid Ahammed, Subhadeep De
 
## Credits

Logo concept created with an AI image tool and chosen by our team. AI tools were also used to help plan and debug the code and prepare documents; the survey, interviews and decisions are the team's own.
