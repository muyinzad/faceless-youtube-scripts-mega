# ⚡ Automation Templates
## AI Script Generation & Workflows

---

## SECTION 1: AI SCRIPT PROMPTS

### ChatGPT Script Generator

```python
# Prompt for generating YouTube scripts

SCRIPT_GENERATION_PROMPT = """
Create a YouTube script about [TOPIC].

Requirements:
- Length: [X] minutes
- Format: [script type - tutorial/listicle/review/etc]
- Tone: [energetic/calm/professional]
- Audience: [target audience]

Structure:
1. HOOK (15 seconds): Attention-grabbing opener
2. INTRO (15 seconds): Who, what, why
3. BODY: [X] main points, [Y] seconds each
4. OUTRO (30 seconds): Recap + CTA

Include:
- Visual cues ([B-roll], [transition], [text overlay])
- Engagement triggers
- SEO keywords: [keywords]

Write the full script now.
"""
```

### Batch Script Generation

```python
import openai

class YouTubeScriptGenerator:
    def __init__(self, api_key):
        self.client = OpenAI(api_key=api_key)
    
    def generate_script(self, topic, format, length_minutes=5):
        """Generate a complete script"""
        
        prompt = f"""
        Create a {length_minutes}-minute YouTube script.
        
        Topic: {topic}
        Format: {format}
        
        Requirements:
        - Hook: 15 seconds, attention-grabbing
        - Intro: 15 seconds, who/what/why
        - Body: Main content, detailed
        - Outro: 30 seconds, CTA
        
        Include [VISUAL CUES] for video editors.
        
        Output the full script now.
        """
        
        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}]
        )
        
        return response.choices[0].message.content
    
    def batch_generate(self, topics):
        """Generate multiple scripts"""
        
        scripts = []
        
        for topic in topics:
            script = self.generate_script(topic)
            scripts.append({
                'topic': topic,
                'script': script
            })
        
        return scripts
```

---

## SECTION 2: WORKFLOW TEMPLATES

### Complete Production Workflow

```
SCRIPT → VOICEOVER → IMAGES → VIDEO → UPLOAD

Step 1: Generate Script (ChatGPT/Claude)
    ↓
Step 2: Create Voiceover (ElevenLabs/Murf)
    ↓
Step 3: Generate Images (Midjourney/DALL-E)
    ↓
Step 4: Create Video (CapCut/InVideo)
    ↓
Step 5: Add Music & Effects
    ↓
Step 6: Export & Upload
    ↓
Step 7: Schedule & Publish
```

### Batch Production Pipeline

```python
class BatchProduction:
    def __init__(self):
        self.scripts = ScriptGenerator()
        self.voice = VoiceoverPipeline()
        self.images = ImageGenerator()
        self.video = VideoEditor()
    
    def create_week_content(self, topics):
        """Create a week of content"""
        
        schedule = {
            'Monday': self.create_video(topics[0]),
            'Wednesday': self.create_video(topics[1]),
            'Friday': self.create_video(topics[2])
        }
        
        return schedule
    
    def create_video(self, topic):
        """Single video creation"""
        
        # Generate script
        script = self.scripts.generate_script(topic)
        
        # Generate voiceover
        voice_file = self.voice.create(script)
        
        # Generate images
        images = self.images.create_for_script(script)
        
        # Create video
        video = self.video.create_slideshow(
            voiceover=voice_file,
            images=images
        )
        
        return video
```

---

## SECTION 3: SCHEDULING TEMPLATES

### Content Calendar Template

| Day | Content Type | Topic | Status |
|-----|-------------|-------|--------|
| Monday | Tutorial | [Topic] | To create |
| Tuesday | Listicle | [Topic] | To create |
| Wednesday | Review | [Topic] | To create |
| Thursday | Story | [Topic] | To create |
| Friday | News | [Topic] | To create |
| Saturday | Compilation | [Topic] | To create |
| Sunday | Repurpose | [Topic] | To create |

### Upload Schedule

```
Best Times to Post (EST):
- 9:00 AM - High engagement
- 12:00 PM - Lunch break
- 3:00 PM - Afternoon
- 6:00 PM - Evening
- 8:00 PM - Prime time
```

---

## SECTION 4: TITLE TEMPLATES

### High-Performing Title Formulas

```
1. "How to [achieve result] in [timeframe]"
2. "[Number] [topic] that [benefit]"
3. "I [action] for [time] - here's what happened"
4. "The truth about [topic]"
5. "[Product] vs [Product] - which is better?"
6. "Is [topic] worth it? [Year] review"
7. "Complete guide to [topic]"
8. "What I learned from [experience]"
9. "[Topic] for beginners - [year]"
10. "Stop doing [X] - do [Y] instead"
```

### A/B Testing Titles

```
A: "How to Lose Weight Fast - Complete Guide"
B: "The Fat Loss Method That Actually Works"

A: "iPhone 15 Review - Honest Thoughts"
B: "iPhone 15 After 1 Month - Worth It?"

A: "10 Study Tips for Students"
B: "Study Smarter, Not Harder - 10 Tips"
```

---

## SECTION 5: THUMBNAIL TEMPLATES

### High-CTR Thumbnail Formulas

| Type | Formula |
|------|---------|
| Number + Text | "5" + "Tips" + Face |
| Before/After | Side-by-side transformation |
| Question | Face + "?" + Topic |
| Reaction | Surprised face + Topic |
| List | Big number + Topic |

### Thumbnail Checklist
- [ ] Face visible (emotional)
- [ ] Bold text (2-3 words)
- [ ] High contrast colors
- [ ] Minimal text
- [ ] Brand colors
- [ ] 1280x720 resolution
- [ ] Testing variations

---

## SECTION 6: SEO TEMPLATES

### Description Template

```
📌 ABOUT THIS VIDEO:
[Short description of video content]

⬇️ TIMESTAMPS:
0:00 - Intro
0:30 - [Topic 1]
[X:XX] - [Topic 2]
[Y:YY] - [Topic 3]
[Z:ZZ] - Conclusion

📱 CONNECT WITH ME:
Instagram: [link]
Twitter: [link]
Website: [link]

🔗 LINKS MENTIONED:
[Link 1]
[Link 2]

#hashtag1 #hashtag2 #hashtag3 #hashtag4 #hashtag5

📧 BUSINESS: [email]

---
Thanks for watching! Like & subscribe for more!
```

### Tag Template

```
primary keyword
secondary keyword
related keywords
how to
tutorial
review
best
[topic] tips
[topic] guide
[topic] 2024
```

---

## SECTION 7: AUTOMATION TOOLS

### Recommended Stack

| Task | Tool | Cost |
|------|------|------|
| Scripts | ChatGPT/Claude | $5-20/mo |
| Voiceover | ElevenLabs | $5-22/mo |
| Images | Midjourney | $10/mo |
| Video Editing | CapCut | Free |
| Scheduling | Buffer | Free |
| Analytics | TubeBuddy | Free |

### Zapier Integrations

```
Trigger: New YouTube video published
→ Action: Post to Twitter
→ Action: Post to Instagram
→ Action: Add to spreadsheet
→ Action: Send email notification

Trigger: New comment on video
→ Action: Send Slack notification
→ Action: Auto-reply (with AI)
```

---

## SECTION 8: QUALITY CHECKLIST

### Pre-Upload Checklist
- [ ] Script reviewed
- [ ] Voiceover recorded
- [ ] Video edited
- [ ] Music added (licensed)
- [ ] Thumbnails created
- [ ] Title optimized
- [ ] Description written
- [ ] Tags added
- [ ] Timestamps added
- [ ] End screen added
- [ ] Cards added
- [ ] Quality checked

### Post-Upload Checklist
- [ ] Added to playlist
- [ ] Scheduled (if applicable)
- [ ] Analytics tracking
- [ ] Community post
- [ ] Social media promotion

---

*Automation & workflow templates ready! ⚡*
