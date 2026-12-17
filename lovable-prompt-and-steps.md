# Lovable Prompt: Love Proposal Website

Idha mulusaa copy panni Lovable-la paste pannunga.
(`[...]` ulla idathula ungal details maathunga.)

---

Build a mobile-first, highly romantic, cinematic "love proposal" website for my girlfriend. It must feel personal, premium and unforgettable, not like a template. Stack: React + Vite + TypeScript + Tailwind + Framer Motion, with Supabase as the backend (database, storage and auth).

## Personal details
- Her name: [AVANGA PEYAR]
- My name: [UNGA PEYAR]
- We met / got together on: [YYYY-MM-DD]
- Language: Tanglish (Tamil written in English letters) mixed with English, warm and playful tone.

## Two parts of the app

### Part 1: Public experience at `/` (she sees this, no login)
Load all content from Supabase. Sections, in this order:

1. **Intro envelope screen.** Dark rose background, floating hearts, a glowing envelope that beats. Text: "Oru surprise irukku..." and a button "Open pannunga". On tap, the envelope opens with an animation, soft confetti, and the background music starts (music is optional; if a `music_path` exists in settings, play it, and always show a small mute/unmute button).
2. **Hero.** "Hey [her name]" in an elegant script font, hero text from settings, and a live counter showing days, hours, minutes and seconds since our start date.
3. **Memories timeline.** Pull from the `memories` table (ordered by `sort_order`, then `memory_date`). Each memory shows title, date, place, story and ALL of its photos from `memory_photos`. On desktop use an alternating timeline; on mobile a single column. Photos open in a full-screen lightbox with swipe, and if a memory has several photos show them as a stacked polaroid-style gallery. Each card reveals with a scroll animation. Photo URLs come from the public Supabase Storage bucket `memories`.
4. **Reasons I love you.** Cards from the `reasons` table, with a soft flip or fade-in animation.
5. **Love letter.** The `letter` text from settings, shown on a paper-style card with a typewriter effect that starts when it scrolls into view.
6. **The proposal.** Full-screen section with the question from settings, e.g. "Will you be mine?".
   - A big **Yes** button that grows every time she tries to click No.
   - A playful **No** button that runs away to a random position when she hovers or touches it, shows funny rotating Tanglish messages ("Please yosichu paaru..."), and shrinks after several tries. It must never be truly clickable.
   - When she taps **Yes**: full-screen celebration with heart confetti, the yes message from settings, and a gentle fade into a "Forever starts now" screen. Save a row in `proposal_responses` (answer = 'yes', no_clicks = number of times she tried No).
7. Footer with "Made with love by [my name]".

Design direction: deep wine and rose gradient background, blush and warm gold accents, glassmorphism cards, script font (Dancing Script or Playfair Display italic) for headings, Poppins or Inter for body. Slow, smooth, emotional animations. Add a subtle floating-hearts background layer and a custom heart cursor on desktop. Must look perfect on a phone (she will open it on her phone), with safe spacing and large tap targets.

Optional privacy: show a tiny passcode screen before the intro (passcode = [DATE like 1402 or her nickname]), with the hint from `passcode_hint` in settings. Make it easy to turn off.

### Part 2: Admin dashboard at `/admin` (only me)
Supabase email + password login (no sign up page). After login:
- **Settings editor:** her name, my name, start date, hero text, letter, proposal question and subtext, yes title and message, passcode hint, background music upload.
- **Memories manager:** add, edit, delete memories. Fields: title, story, date, place. **Multi-photo upload with drag and drop** (many photos at once, preview thumbnails, progress bar, automatic compression to about 1600px max width before upload to the `memories` storage bucket). Reorder photos and memories by drag and drop, set captions, delete photos.
- **Reasons manager:** add, edit, delete, reorder.
- **Her answer:** a card showing whether she has answered, when, and how many times she tried to click No (laugh at that).
- A "Preview" button that opens `/` in a new tab.
The admin UI should be clean, simple and mobile friendly so I can add memories from my phone.

## Supabase
Connect to Supabase. I will run this SQL myself, so use exactly these tables and names: `site_settings` (single row, id = 1), `memories`, `memory_photos` (memory_id, photo_path, caption, sort_order), `reasons`, `proposal_responses`, and the public storage bucket `memories`. Public visitors can only read; only the logged in admin can write, except that anyone can insert into `proposal_responses`.

## Quality bar
- Loading skeletons and graceful empty states (if there are no photos yet, show a soft placeholder, never a broken image).
- Lazy load images, optimise for slow mobile networks.
- No hard coded demo content in the final version; everything comes from Supabase. Seed nice placeholder text only through the admin defaults.
- Accessible contrast, and respect "prefers-reduced-motion".
- Clean, well commented code so I can open it in Antigravity and change things.

---

# Steps

## A. Supabase
1. supabase.com > New project (strong DB password save pannunga).
2. SQL Editor > `supabase-schema.sql` paste > Run.
3. Authentication > Users > Add user (unga email + password).
4. Authentication > Providers > Email > "Allow new users to sign up" OFF.

## B. Lovable
1. Lovable-la new project > mela ulla prompt paste.
2. Supabase connect pannunga (Lovable-oda Supabase integration, project select pannunga).
3. `/admin`-la login panni, memories + photos upload pannunga.
4. Publish pannina link ready. Adhai thaan avangalukku anuppanum.

## C. Antigravity-la open panna
1. Lovable > GitHub connect > repo create (project auto sync aagum).
2. Antigravity-la: Open Folder / Clone repository > antha GitHub repo.
3. Terminal-la:
   ```
   npm install
   npm run dev
   ```
4. Supabase keys venumna project-la `.env` / `src/integrations/supabase/client.ts` paarunga (URL + anon key, Supabase > Project Settings > API-la irukkum). Service role key-ai ethilayum podaadheenga.
5. Antigravity-la agent kitta "intha section-ai konjam romantic-aa maathu" nu sollalaam; maatram GitHub-la push panna Lovable-layum update aagum.

## D. Avangalukku anuppurathukku munnaadi
- Phone-la full-aa test pannunga (intro > scroll > Yes).
- Ellaa photos load aaguthaannu paarunga.
- Password / passcode ready-aa vechukonga.
- Sariyaana nerathula link anuppunga, illa QR code print panni card-la kodunga.
