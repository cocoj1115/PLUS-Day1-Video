# PLUS Intro Video — Storyboard

The shot list for the film as built in v4. **v5 adds pacing:** `tools/pace.py` inserts 0.35 s of silence after
every sentence and a 0.8 s hold at the end of every scene, so v5 runs ~2:06 and every time below shifts later.
The times in this list (and the cues in the scene files) stay in the original v4 voiceover time.

- **Length:** v4 1:51 → v5 2:06 (paced voiceover 2:03 + 0.3 s lead-in + ~2.8 s closing hold)
- **Format:** 1920×1080, 30 fps, hand-drawn style from the PLUS Teacher Handbook (`design/brand.md`)
- **Voice:** HeyGen "Cassidy – Expressive & Imaginative"
- **Audio:** voiceover + small sound effects on on-screen actions. No music bed; a short chime at the logo and at "You've got this!".

## Cast

| Role | Played by |
|---|---|
| You (the student) | Pink **Plus** mascot |
| Your tutor | Blue **Equals** mascot, usually inside a video-call tile |
| Real tutors | The PLUS team photo with the Carnegie Mellon University wordmark |
| Teacher | Yellow **Divide** mascot |
| Other students | Green **Greater-than**, coral flower, cyan wave mascots |

## Visual rules

- One continuous world: the hill landscape runs through the whole film; between scenes the camera slides **left** along it.
- Zoom only for meaning: the camera pushes **into** the Zoom window (scene 3 → 4, a matched cut) and pulls **back** to the rooms map (scene 4).
- Every item appears when the voice names it. On-screen text is short labels only.
- Zoom UI is drawn in the handbook style, not screenshots. Doodles are rough.js lines with a crayon grain (`tools/node/doodles.mjs`).

---

### 1 · Welcome — 0:00–0:07
| Time | Voiceover | Picture |
|---|---|---|
| 0:00 | — | Cream paper; the hills rise in. |
| 0:00.6 | "Welcome to PLUS!" | Title word by word; PLUS logo pops in; highlighter under "PLUS!". |
| 0:01.8 | "We're excited to meet you." | Four mascots pop up over the hill and wave. |
| 0:02.6 (v5) | "…meet **you**." | A pink **"You"** tag pops above the pink Plus, who hops; it stays for the rest of the scene. Roles are labelled just in time, when the voice names them: the tutor's tile says "Tutor" at "online tutor", the teacher gets a **"Your teacher"** tag at "your teacher" in scene 3. |
| 0:03.5 | "PLUS helps you learn math…" | Title moves up; a laptop is drawn in pencil; "3x + 5 = 20" appears. |
| 0:06.0 | "…from an online tutor." | The tutor's video tile and a "Hi!" bubble appear inside the screen. |

### 2 · Who is your tutor? — 0:07–0:24
| Time | Voiceover | Picture |
|---|---|---|
| 0:07.7 | "So, who is your tutor?" | A big question mark above the student. |
| 0:09.5 | "…a college student, usually from Carnegie Mellon University." | It becomes a taped polaroid of the PLUS team; caption "PLUS tutors from" + the CMU wordmark. |
| 0:13.7 | "They'll get to know you, answer your questions, and help you work through tricky problems." | Three hand-drawn speech bubbles, one per phrase. |
| 0:18.4 | "It's okay to make mistakes or say, 'I don't understand yet.'" | A mistake on paper (7 × 8 = 54, struck out); the student's speech bubble fills word by word and "yet" pops in. |
| 0:22.5 | "That's part of learning!" | The right answer (56), a check, stars, a happy hop. |

### 3 · Getting started — 0:24–0:38
| Time | Voiceover | Picture |
|---|---|---|
| 0:24.6 | "Here's how to get started." | Label "Getting started". |
| 0:26.0 | "First, put on your headphones…" | Headphones drop onto the student. |
| 0:27.5 | "…join Zoom using the link your teacher gives you." | The teacher shows a link card; a cursor clicks it. v5: a "Your teacher" tag pops beside the teacher on "teacher". |
| 0:30.5 | "Open your math software, too." | A laptop with the Zoom window and the math window side by side. |
| 0:32.3 | "Keep both open during tutoring." | A check above each window. |
| 0:34.1 | "You'll start in the main Zoom room, where the tutors will welcome you." | The camera pushes into the Zoom window: the main room grid; tutors wave. Ends on exactly the first frame of scene 4. |

### 4 · Your breakout room — 0:38–0:57
| Time | Voiceover | Picture |
|---|---|---|
| 0:38.5 | "Next, your tutor will move you into your own breakout room…" | Your cell lifts out of the grid and lands in a smaller room. |
| 0:43.4 | "You might only see yourself at first." | Just your tile, an empty slot beside it. |
| 0:45.4 | "That's okay! You're in the right place." | Sticker: "You're in the right place". |
| 0:47.6 | "Your tutor helps a few students and visits their rooms one at a time." | The camera pulls back to a map of four rooms. The tutor walks along a path; at each room its video tile slides into that room's empty slot, then leaves. |
| 0:51.5 | "Stay in your room and start your math work." | The camera returns to your room; a worksheet slides up in your tile and the math is written. |
| 0:54.1 | "Your tutor will come to you." | The tutor walks over to your room. |

### 5 · When your tutor joins — 0:57–1:08
| Time | Voiceover | Picture |
|---|---|---|
| 0:57.8 | "When your tutor joins, say hello!" | The tutor's tile slides into the slot; both say "Hi!". |
| 1:00.2 | "Make sure you can hear each other." | Sound waves between the tiles; a check. |
| 1:01.9 | "Then share your screen so they can see your math." | Toolbar; the cursor clicks Share Screen; your work opens up. |
| 1:04.5 | "Show them what you've tried, and tell them where you need help." | The steps appear; the stuck step is circled; "Stuck here!". |

### 6 · Math goals + fruit snack — 1:08–1:20
| Time | Voiceover | Picture |
|---|---|---|
| 1:08.2 | "Your tutor will also help you set math goals…" | Notepad: "My goals this week". |
| 1:11 | "…how much time you'll spend practicing…" | "Practice 30 min". |
| 1:13 | "…or how much work you'll finish." | "Finish 10 lessons". |
| 1:14.6 | "Each week, if you reach at least one of your goals…" | Goal 1's bar fills; a check. |
| 1:17.5 | "…you can earn a fruit snack from your teacher!" | The teacher appears; a fruit-snack pack with a matching tilted label; the mascots cheer. |

### 7 · When your tutor steps out — 1:20–1:40
| Time | Voiceover | Picture |
|---|---|---|
| 1:20.1 | "Sometimes, your tutor will step out to help another student." | The tutor waves and slides out: "Helping another student…". |
| 1:23.5 | "Stay in your room and keep working." | The student keeps writing. |
| 1:25.4 | "They'll check back in with you." | A curved arrow from the empty slot back to you. |
| 1:26.9 | "Need help before they return?" | A question mark next to the line in your workspace. |
| 1:28.5 | "Click 'Raise Hand' in Zoom." | Toolbar; the cursor clicks Raise Hand; a hand appears on your tile. |
| 1:30.4 | "While you wait, try another step or another problem…" | Two stickers, one per idea: "Try another step" and "Try another problem". |
| 1:34.9 | "If you can't hear your tutor or can't share your screen, let your teacher know." | Two problem icons appear, then fly along curves to the teacher, who catches them and gives a thumbs-up. |

### 8 · Outro — 1:40–1:51
| Time | Voiceover | Picture |
|---|---|---|
| 1:40.1 | "Keep practicing, ask questions, and take it one step at a time." | Stepping stones "Practice" · "Ask" · "One step at a time"; the student hops across. |
| 1:44.5 | "Your tutor is here to help you reach your goals." | The tutor joins; a large "Goals" flag. |
| 1:46.7 | "You've got this!" | Everyone cheers; "You've got this!" with a small centred PLUS logo. Held to the end. |
