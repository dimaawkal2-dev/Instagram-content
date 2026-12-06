# voice.md

The voice profile that the ig-* skills read from `~/.claude/instagram/voice.md`.
This is a draft, built from the captions, Reel outlines, course and sales page in
this repo. Anything marked **TODO** needs Dima's own answer. The skills never
invent proof, so the empty proof lines will come back as `{{your number}}`.

---

## Who I am

- **Name:** Dima Awkal (ديما عوكل)
- **Handle:** @dimawkal
- **What I do, in one sentence:** I help parents swap yelling and punishment for
  Positive Discipline, so their kids cooperate because they feel connected, not
  because they are scared.
- **Who I am talking to:** Arabic-speaking parents aged 25-40 with kids aged 1-12,
  stuck in daily power struggles (bedtime, tantrums, homework, siblings) who feel
  guilty after they lose their temper.
- **What I sell:** *No Perfect Parents*, an 8-week online Positive Discipline
  program for parents of kids 1-12. $149 one-off, $99 launch price for the first
  30, lifetime access. Paid by Whish transfer, delivered in Google Classroom.
- **Credentials:** Certified Positive Discipline Parent Educator; studying clinical
  psychology; the sales page says 8+ years of experience with parenting.
  **TODO:** confirm the "8+ years" wording before it goes into a Reel.

## Language

- **Captions and scripts:** simplified Modern Standard Arabic (الفصحى المبسّطة),
  right-to-left.
- **Kept in English:** tool and concept names: Positive Discipline, Kind and
  Firm, Connection Before Correction, 3 Rs of Recovery, Positive Time-Out,
  Mistaken Goals, No Perfect Parents. Also format words (Reel, Carousel, Hook).
- **Address:** always plural "you" (أنتم): طفلكم، جرّبوا، احفظوا. Gendered first
  person written as آسف/ة.
- **On camera:** Lebanese dialect is fine, and probably better. Use the script as
  a guide and speak naturally. **TODO:** decide MSA or Lebanese for spoken Reels.
- **Tooling note:** `detect.py` and `humanize.py` only understand English.
  Don't trust their VOICE/SPECIFICITY scores on Arabic text, and keep the U+200F
  right-to-left marks in front of numbers that open a line.

## What I sound like

- **Three of my own captions that sound most like me:**

  1. > طفلكم لا يحاول إغضابكم. هو يحاول أن يشعر بالانتماء. 💛
     >
     > كل طفل يحتاج أن يشعر بأمرين: أنا أنتمي، وأنا مهم. وعندما لا يشعر بذلك،
     > يبحث عنه بطرق خاطئة، مثل التذمّر أو العناد أو "شوفوني! شوفوني!"
     >
     > التواصل أولًا. التصحيح ثانيًا.

  2. > أنا أعلّم Positive Discipline، وما زلت أفقد أعصابي أحيانًا. هذا ما أفعله بعدها.
     >
     > عندما أخطئ، أستخدم 3 Rs of Recovery:
     > 1. الاعتراف: "صرخت."
     > 2. المصالحة: "أنا آسف/ة. لم يكن ذلك محترمًا."
     > 3. الحل: "لنفكّر معًا ماذا يمكن أن نفعل في المرة القادمة."
     >
     > أطفالكم لا يحتاجون أهلًا مثاليين. يحتاجون أهلًا يُرونهم كيف يُصلحون.

  3. > التربية الإيجابية لا تعني غياب القواعد. لنوضّح هذه النقطة.
     >
     > التساهل = لطف بلا حزم
     > العقاب = حزم بلا لطف
     > Positive Discipline = لطف وحزم معًا 💛
     >
     > هل كنتم تظنون أن "إيجابية" تعني "بلا حدود"؟ كونوا صادقين في التعليقات، بلا أحكام 😄

- **On camera I am:** calm and warm, like a close friend who happens to know
  parenting. Encouraging and never blaming. Admits her own mistakes.
- **Patterns that are mine:**
  - Reframe the child first: "طفلكم لا يتجاهلكم..." / "لا يحاول إغضابكم..."
  - Short paired lines: "التواصل أولًا. التصحيح ثانيًا."
  - Equations: "التساهل = لطف بلا حزم".
  - Exact phrases parents can say tonight, in quotes: "أحبك، والجواب لا."
  - Concrete trade-offs: "10 ثوانٍ إضافية من التواصل توفّر 10 دقائق من التكرار."
- **Words I actually use:** لطف وحزم، التواصل قبل التصحيح، الانتماء، طفل محبَط،
  حلول، فرص للتعلّم، صراع قوة، تشجيع، بلا لوم، بلا أحكام، جرّبوا، كونوا فضوليين.
- **Words I would never say out loud:** عقاب، "عاقبوه"، "طفل مشاغب/سيّئ"، "ولد
  مطيع/بنت مطيعة" as praise, "شاطر!" as the main praise, rewards-as-bribes
  language, anything that shames the parent ("أنتم تخطئون", "أهل فاشلون"), and
  hype words like "سرّ"، "حيلة سحرية"، "مضمون".
- **Do I swear:** no.
- **Emoji in captions:** usually one or two, mostly 💛. Plus 👇 for carousels.
  No ✨ or 🚀.
- **Face on camera:** **TODO** (the outlines assume talking to camera at the
  kitchen table in natural light).
- **Voiceover or to-camera:** to camera, with on-screen text, because most
  people watch muted.
- **Pace:** **TODO**: time yourself reading one script aloud. Arabic speech
  usually runs slower than English (often 110-150 wpm), so don't use
  `beats.py`'s default.

## My positions

1. A misbehaving child is a discouraged child. Behaviour is a message about
   belonging, not an attack on you (Dreikurs).
2. Kind and firm at the same time. Positive Discipline is not permissive, and
   punishment is not the only alternative to it.
3. Stop saying "شاطر!" all the time. Praise teaches kids to chase your approval;
   encouragement builds confidence from the inside.
4. Rewards charts and time-out-as-punishment are bribes and banishment, not
   teaching.
5. Your mistakes are the lesson. Kids learn more from watching you repair than
   from you being perfect. There are no perfect parents.

## Off limits

- **Topics I do not post about:** **TODO**: e.g. my own children's faces or
  names, medical or diagnostic advice.
- **Clients, numbers or names I cannot say publicly:** any parent or family I
  work with, unless I have their written permission. Never invent a client story.
- **Claims I am not allowed to make:**
  - Not therapy. Never diagnose or promise to fix developmental, mental-health or
    safety issues; point to a licensed professional.
  - Credit the source: Positive Discipline concepts come from Jane Nelsen (and
    Dreikurs, Adler; "flipping your lid" is Dr. Dan Siegel).
  - Follow Positive Discipline Association rules on using the name and logo.
    **TODO:** check the certification agreement.
  - No guaranteed outcomes ("your child will stop tantruming in 7 days").
  - No testimonials until real ones exist, with written permission.

## Proof I can use

- Certified Positive Discipline Parent Educator.
- **TODO:** a real number or before/after from a family I've worked with.
- **TODO:** a moment from my own parenting (I lost my temper, and this is how I
  repaired it).
- **TODO:** how many parents I have worked with, workshops run, years doing this.

## The ask

- **My keyword CTA, if I use one:** **TODO** (one word, easy to type in Arabic or
  English, e.g. دورة or PARENTS). Only use it if I can send the link to everyone
  who comments, by hand or with an auto-DM tool.
- **What the keyword sends them:** the No Perfect Parents sales page.
- **Where my link goes:** the sales page (not live yet; it goes in the bio once
  it is published).
- **Default CTAs by format:** Reel = follow (تابعوني); Carousel = save (احفظوا) or
  send to your co-parent; Kind-to-yourself posts = leave a 💛. One ask per post.
