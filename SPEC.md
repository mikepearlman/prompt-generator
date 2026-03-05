# AI Influencer Prompt Generator — Build Spec

## Overview
A web app that generates JSON prompts for AI influencer image creation. Users pick plain English options → app assembles detailed JSON prompts behind the scenes using meta prompting techniques for ultra-realism.

## UI Architecture: 3-Layer Progressive Disclosure

### Layer 1 — Plain English Selectors (what user sees)
Simple dropdowns/buttons with human-readable labels. Each selection maps to detailed prompt text on the backend.

### Layer 2 — Tweak (tap any trait to change it)
After generation, user sees what was selected. Tap any to swap via dropdown.

### Layer 3 — Fine Tune (expand to edit raw prompt text)
Expand arrow on any trait reveals the actual detailed description going into JSON. User can edit directly.

## Selector Categories

### 1. Ethnicity / Heritage (pick up to 3 for blended looks)
**Groups:**
- Asian/Pacific Islander: Japanese, Korean, Filipina, Thai, Southeast Asian, Chinese, Vietnamese, Native Hawaiian, Samoan-Hawaiian
- Black/African Descent: Black/African American, West African, Nigerian, Barbadian-Black, Ethiopian-Moroccan, Irish-Ghanian, Jamaican
- Latina/Hispanic: Latina, Mexican-Italian, Mexican-Puerto Rican, Cuban-White, Mixed Latina, Brazilian, Dominican, Colombian, Peruvian, Oaxacan
- White/Caucasian: Nordic/Scandinavian, Eastern European, Italian, British, Australian, White-Jewish, French, German, Swedish, Polish, Greek-Indian
- Middle Eastern/South Asian: Arab/Middle Eastern, Indian
- Mixed/Biracial: Biracial/Mixed heritage

### 2. Age Range
- 18-21, 22-25, 26-30, 31-35, 36+

### 3. Body Type
- Petite, Slim, Athletic, Slim-Curvy, Hourglass, Curvy-Athletic, Voluptuous/Thick, Lean-Athletic, Toned

### 4. Height
- 5'0"-5'3" (Petite), 5'4"-5'6" (Average), 5'7"-5'9" (Tall), 5'10"+ (Model)

### 5. Face Shape
- Heart, Oval, Square, Diamond, Round, Long

### 6. Facial Features (sub-selectors)
- **Nose:** Button, Roman, Aquiline, Snub, Wide, Upturned
- **Eye Shape:** Almond, Upturned, Downturned, Hooded, Round, Monolid, Doe Eyes, Fox-Eye
- **Eye Color:** Hazel, Ice Blue, Emerald Green, Amber, Brown, Heterochromia
- **Lip Shape:** Full, Pouty, Thin, Bee-Stung, Asymmetrical
- **Smile/Teeth:** Perfect, Slight Gap, Crooked, One Snaggle, Braces
- **Expression:** Smize, Smirk, Intense, Soft, Quirky (one brow raised), Deadpan

### 7. Skin Tone & Texture
- **Tone:** Porcelain/Ivory, Light-Medium, Olive, Warm Tawny, Caramel, Golden, Deep Mahogany, Sun-Kissed
- **Texture:** Flawless Glass, Dewy, Sun-Kissed with Freckles, Minor Imperfections, Ultra-Detailed Texture

### 8. Hair (3 sub-selectors)
- **Color:** Platinum/Icy Blonde, Honey Blonde, Ash Brown, Jet Black/Raven, Auburn/Chestnut, Pastel Pink, Lavender, Midnight Blue, Silver-Blue Holographic, Two-Toned Purple/Black, Silver-Grey, Neon Green, Teal, Violet, Redhead, Split-Dye
- **Style:** Long Wavy, Sleek Bob, Box Braids, Space Buns, Messy Bun, High Ponytail, Natural 4C Coils, Wolf-Cut, Mohawk, Dreads, Vintage Waves, Buzz Cut, Ringlets, Pixie, Shoulder Length
- **Texture:** Straight (1A), Wavy (2C), Curly (3B), Coily (4C), Kinky, Textured
- **Accents (optional):** None, Crystal Clips, Dried Flowers, LED/RGB Pins

### 9. Clothing Style
- Casual/Everyday, Lingerie/Intimate, Swimwear, Gym/Athletic, Dressed Up/Glam, Streetwear, Cottagecore, Cyberpunk/Techwear, Goth/Alternative, Professional, Cosplay/Fantasy
(Each maps to specific clothing items from the database)

### 10. Accessories Level
- None, Minimal (1-2 items), Some (3-4 items), Loaded (5+ statement pieces)

### 11. Piercings
- None, Subtle (nose stud, small earrings), Moderate (septum, multiple ear), Heavy (facial piercings, industrial bar, snake bites)

### 12. Tattoos
- **Amount:** None, One Small, A Few, Sleeves/Heavy
- **Style:** Fine-Line, Traditional, Blackwork, Watercolor, Anime, Geometric

### 13. Flaw (CRITICAL — the differentiator) ⭐
**Every persona MUST have at least one flaw. This is non-negotiable.**
- **Flaw Type:** (pick one or more)
  - Slightly crooked tooth
  - One eye 2mm higher
  - Tiny eyebrow scar
  - Faint acne scars
  - Beauty mark cluster
  - Gap teeth
  - One dimple only
  - Faint stretch marks
  - Dark undereye circles
  - Visible crooked teeth
  - Subtle lazy eye
  - Burn scar (shoulder/collarbone)
  - Surgical scar (ribs)
  - Port-wine birthmark (neck)
  - Healed cleft lip scar
  - Vitiligo patches
  - Large facial burn scar
  - Missing finger/part
  - Prominent facial asymmetry
  - Overbite
  - Redness on cheeks
  - Pimple/acne patch
- **Intensity:** Subtle (barely noticeable), Moderate (clearly visible), Prominent (defining feature)

### 14. Scenery / Location
- Car Selfie (passenger seat, golden hour)
- Bathroom Mirror Selfie
- Bedroom Selfie
- Beach/Pool
- Gym/Fitness
- Coffee Shop
- Rooftop/Balcony
- Street/Urban
- Nature/Outdoors
- Studio/Professional
- Party/Nightlife
- Cozy Home (couch, bed)

### 15. Photo Style
- iPhone Selfie (raw, casual, slight grain)
- Mirror Selfie (bathroom/bedroom)
- Professional Studio (85mm f/1.4, 3-point lighting)
- Candid/Paparazzi (caught off-guard)
- Film Camera (Kodak Portra 400, grain)
- Instagram Aesthetic (curated but natural)
- TikTok/Vertical Video Still (9:16)
- Polaroid/Retro

### 16. Mood / Expression
- Playful, Sultry, Innocent, Confident, Candid/Caught-Off-Guard, Mysterious, Intense, Chill/Relaxed

### 17. Aesthetic / Vibe Archetype
- Goth, E-Girl, Soft-Girl, Cottagecore, Streetwear, Y2K, Cyberpunk, Kawaii, Dark Academia, Barbie, Bohemian, Corporate Chic, Party Girl, Vintage Noir, Punk, Mermaid-core, Tradwife, Rich Mom, Raver

## Meta Prompting Techniques (Built Into Backend)

### Camera Meta Token Stacks
Every prompt automatically includes camera simulation tokens based on Photo Style selection:
- iPhone: "raw iPhone 15 Pro selfie, slight motion blur, film grain, imperfect framing"
- Professional: "shot on Sony A7III, 85mm f/1.4 lens, three-point lighting setup, shallow depth of field"
- Film: "shot on Kodak Portra 400, film grain, soft focus, warm nostalgic tones"
- Cinematic: "shot on RED Raptor, ARRI Alexa 35, Cooke S4 40mm lens"

### Anti-AI Detection (Auto-Injected)
Every prompt automatically includes:
```
raw photo, imperfect skin texture, real human proportions, pores visible, 
slight motion blur, natural daylight, candid moment, film grain
```

### Negative Prompt Block (Auto-Injected)
```
-no plastic appearance, -no perfectly symmetrical face, -no airbrushed skin, 
-no artificial lighting, -no perfect teeth, -no blurred blemishes, 
-no perfect makeup, -no Instagram filter look, -no perfect eyebrows, 
-no overly posed expression
```

### Environmental Realism Tokens
Based on scenery selection, auto-inject "lived-in" details:
- Bathroom: "cluttered counter, shampoo bottles, water drops on mirror, fluorescent lighting"
- Car: "dirty windshield, sun visor visible, seatbelt visible, dashboard reflection"
- Bedroom: "unmade bed visible, clothes on chair, phone charger cord"

### The Universal God Stack
Force maximum realism: "maximum cinematic realism, zero AI sheen, studio grade authenticity"

## JSON Output Structure
The generator should output JSON matching the format from the Nano Banana trending prompts:

```json
{
  "subject": {
    "description": "...",
    "age": "...",
    "expression": { "eyes": "...", "mouth": "...", "overall": "..." },
    "hair": { "color": "...", "style": "...", "texture": "..." },
    "body": { "type": "...", "height": "..." },
    "face": { "shape": "...", "features": "...", "makeup": "..." },
    "skin": { "tone": "...", "texture": "...", "flaws": "..." },
    "clothing": { "top": { "type": "...", "fit": "..." }, "bottom": { "type": "...", "fit": "..." } },
    "tattoos": { "locations": "...", "style": "...", "details": "..." },
    "piercings": "..."
  },
  "accessories": { ... },
  "photography": {
    "camera_style": "...",
    "lighting": "...",
    "angle": "...",
    "shot_type": "...",
    "texture": "...",
    "aspect_ratio": "..."
  },
  "background": {
    "setting": "...",
    "elements": [...],
    "atmosphere": "...",
    "lighting": "..."
  },
  "flaw": {
    "type": "...",
    "intensity": "...",
    "description": "..."
  },
  "vibe": {
    "energy": "...",
    "mood": "...",
    "aesthetic": "..."
  },
  "negative_prompt": "...",
  "meta_tokens": "..."
}
```

## Tech Stack
- Single HTML file with Tailwind CSS CDN (for fast iteration)
- No framework needed for MVP
- Local storage for saving personas
- Copy-to-clipboard for JSON output
- Dark theme, modern UI
- Mobile-responsive (Mike uses phone too)

## Key Features
1. **Persona Creator Mode** — pick traits, generate JSON, save persona
2. **Content Generator Mode** — load saved persona, only change scene/outfit/camera
3. **Randomizer** — random button per category OR full random
4. **Copy Prompt** — one-click copy of complete JSON
5. **Save/Load Personas** — localStorage persistence
6. **Preview Panel** — shows the assembled JSON in real-time as you pick
