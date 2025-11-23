# Kominote TWOKECRYPTO
# NIVO 2: Entèmedyè - Kijan AI Fonksyone

## Chapit 6: Machine Learning

### Ki Sa Machine Learning Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│              MACHINE LEARNING (ML)                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ML = Machin ki APRANN de done, pa de règ ekri               │
│                                                                 │
│  ANALOJI:                                                       │
│  Timoun aprann ki sa yon chat ye                              │
│  • Pa paske paran di "chat gen 4 pat, pwèl..."               │
│  • Men paske li WÈ anpil chat                                 │
│  • Sèvo li fè koneksyon otomatikman                          │
│                                                                 │
│  ML MENM BAGAY:                                                 │
│  • Bay AI anpil egzanp (done)                                 │
│  • AI jwenn patèn poukont li                                  │
│  • AI ka rekonèt nouvo egzanp                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### 3 Tip Machine Learning

```
1. SUPERVISED LEARNING (Aprantisaj Sipèvize)
┌─────────────────────────────────────────────────────────────────┐
│  Ou bay AI done AK repons kòrèk                                │
│                                                                 │
│  Egzanp: Rekonèt spam                                          │
│  Done: 10,000 email                                            │
│  Label: "spam" oswa "pa spam" pou chak                        │
│  AI aprann diferans la                                         │
│                                                                 │
│  ITILIZASYON:                                                   │
│  • Klasifikasyon (spam/pa spam, chat/chyen)                   │
│  • Prediksyon pri (kay, aksyon)                               │
│  • Dyagnostik medikal                                         │
└─────────────────────────────────────────────────────────────────┘

2. UNSUPERVISED LEARNING (Aprantisaj San Sipèvizyon)
┌─────────────────────────────────────────────────────────────────┐
│  Ou bay AI done SAN repons                                     │
│  AI jwenn patèn poukont li                                    │
│                                                                 │
│  Egzanp: Segmantasyon kliyan                                  │
│  Done: 100,000 kliyan ak konpòtman yo                         │
│  AI gwoup kliyan ki sanble                                    │
│  San ou di li ki gwoup                                        │
│                                                                 │
│  ITILIZASYON:                                                   │
│  • Clustering (gwoup done)                                    │
│  • Anomali detection (fwod)                                   │
│  • Rekòmandasyon                                              │
└─────────────────────────────────────────────────────────────────┘

3. REINFORCEMENT LEARNING (Aprantisaj pa Rekonpans)
┌─────────────────────────────────────────────────────────────────┐
│  AI aprann pa eseye e jwenn rekonpans/pinisyon               │
│                                                                 │
│  Egzanp: Jwe jwèt                                              │
│  AI jwe 1 milyon fwa                                          │
│  Genyen = rekonpans, Pèdi = pinisyon                         │
│  AI amelyore estrateji                                        │
│                                                                 │
│  ITILIZASYON:                                                   │
│  • Jwèt (AlphaGo, chess)                                      │
│  • Robot                                                       │
│  • Trading                                                     │
│  • Machin otonòm                                              │
└─────────────────────────────────────────────────────────────────┘
```

---

### Pwosesis ML

```
ETAP MACHINE LEARNING:

ETAP 1: KOLEKTE DONE
┌─────────────────────────────────────────┐
│  Plis done = pi bon modèl              │
│  Done dwe:                              │
│  • Bon kalite                           │
│  • Reprezantatif                        │
│  • San twòp erè                         │
└─────────────────────────────────────────┘
        ↓
ETAP 2: PREPARE DONE
┌─────────────────────────────────────────┐
│  Netwaye done                           │
│  • Retire erè                           │
│  • Ranpli vid                           │
│  • Standardize fòma                     │
└─────────────────────────────────────────┘
        ↓
ETAP 3: CHWAZI MODÈL
┌─────────────────────────────────────────┐
│  Ki algoritm?                           │
│  • Linear Regression                    │
│  • Decision Tree                        │
│  • Neural Network                       │
│  • etc.                                 │
└─────────────────────────────────────────┘
        ↓
ETAP 4: ENTRENE MODÈL
┌─────────────────────────────────────────┐
│  Bay modèl done entrènman              │
│  Modèl ajiste paramèt li               │
│  Jiskaske li aprann patèn             │
└─────────────────────────────────────────┘
        ↓
ETAP 5: EVALYE
┌─────────────────────────────────────────┐
│  Teste ak done nouvo                   │
│  Mezire presizyon                      │
│  Ajiste si nesesè                      │
└─────────────────────────────────────────┘
        ↓
ETAP 6: DEPLOY
┌─────────────────────────────────────────┐
│  Mete nan pwodiksyon                   │
│  Itilizatè ka itilize li               │
│  Kontinye monitore                     │
└─────────────────────────────────────────┘
```

---

## Chapit 7: Deep Learning & Neural Networks

### Ki Sa yon Neural Network Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│              NEURAL NETWORK (Rezo Neronal)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  = Modèl ML enspire de sèvo imen                              │
│                                                                 │
│  SÈVO IMEN:                                                     │
│  • 86 milyad neròn                                            │
│  • Konekte pa sinaps                                          │
│  • Enfòmasyon pase de neròn a neròn                          │
│                                                                 │
│  NEURAL NETWORK:                                                │
│  • Neròn atifisyèl (nœud)                                     │
│  • Konekte pa "pwa" (weights)                                 │
│  • Done pase de kouch a kouch                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Achitekti Neural Network

```
ESTRIKTI:

INPUT LAYER          HIDDEN LAYERS         OUTPUT LAYER
(Done antre)         (Pwosesis)            (Rezilta)

    ○                    ○                     ○
    │╲                 ╱│╲                   ╱│
    │ ╲               ╱ │ ╲                 ╱ │
    ○──────────────────○─────────────────────○
    │ ╱               ╲ │ ╱                 ╲ │
    │╱                 ╲│╱                   ╲│
    ○                    ○                     ○


EGZANP: Rekonèt Chif Ekri

INPUT: Imaj 28×28 pixels = 784 neròn
HIDDEN: 2 kouch ak 128 neròn chak
OUTPUT: 10 neròn (pou chif 0-9)

Imaj antre → Pwosesis → Soti "7" (pa egzanp)
```

---

### Deep Learning

```
┌─────────────────────────────────────────────────────────────────┐
│              DEEP LEARNING                                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Deep Learning = Neural Network ak ANPIL kouch               │
│                                                                 │
│  "Deep" = Profondè (anpil hidden layers)                      │
│                                                                 │
│  SHALLOW:        DEEP:                                         │
│  2-3 kouch       10-100+ kouch                                │
│  Travay senp     Travay konplèks                              │
│                                                                 │
│  GPT-4: ~100+ milyad paramèt!                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

POUKISA "DEEP" PI BON?

Kouch 1: Aprann fòm senp (liy, kwen)
Kouch 2: Konbine pou fòm pi konplèks (sèk, triyang)
Kouch 3: Fè objè senp (je, nen)
Kouch 4+: Fè konsèp konplèks (figi, moun)

Plis kouch = konprann pi konplèks
```

---

## Chapit 8: NLP - Langaj Natirèl

### Ki Sa NLP Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│        NLP = Natural Language Processing                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  = AI ki konprann ak pwodui langaj imen                       │
│                                                                 │
│  DEFI:                                                          │
│  Langaj imen KONPLÈKS:                                         │
│  • Anbigyite: "Bank" = bank lajan oswa rivyè?                 │
│  • Kontèks: "Li" = gason oswa fi?                             │
│  • Sarkasm: "Bèl travay!" (ka negatif)                        │
│  • Kiltirèl: Ekspresyon, idiom                                │
│                                                                 │
│  NLP rezoud pwoblèm sa yo!                                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Aplikasyon NLP

```
APLIKASYON NLP:

1. CHATBOTS & ASISTAN
   ├── ChatGPT, Claude, Siri
   ├── Konprann kesyon ou
   └── Jenere repons natirèl

2. TRADIKSYON
   ├── Google Translate
   ├── DeepL
   └── Tradiksyon an tan reyèl

3. ANALIZ SANTIMAN
   ├── Konnen si review pozitif/negatif
   ├── Siveye sosyal medya
   └── Opinyon piblik

4. REZIME OTOMATIK
   ├── Rezime atik long
   ├── Ekstrè enfòmasyon kle
   └── Dokiman legal/medikal

5. RECHÈCH
   ├── Google Search
   ├── Konprann entansyon
   └── Jwenn rezilta relevan

6. KOREKSYON
   ├── Grammarly
   ├── Spell check entèlijan
   └── Estil writing
```

---

### Kijan ChatGPT Fonksyone

```
TRANSFORMER ARCHITECTURE:

ChatGPT baze sou "Transformer" (2017)

PWOSESIS:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. TOKENIZATION                                               │
│     "Bonjou, ki jan ou ye?" →                                 │
│     ["Bonjou", ",", "ki", "jan", "ou", "ye", "?"]             │
│                                                                 │
│  2. EMBEDDING                                                   │
│     Chak token → vektè (lis nimewo)                           │
│     "Bonjou" → [0.2, -0.5, 0.8, ...]                          │
│                                                                 │
│  3. ATTENTION                                                   │
│     Ki mo konekte ak ki lòt mo?                               │
│     "Li" refere a ki moun?                                    │
│                                                                 │
│  4. PREDICTION                                                  │
│     Predi PWOCHEN mo ki pi pwobab                             │
│     "Ki jan ou" → "ye" (pi pwobab)                            │
│                                                                 │
│  5. GENERATION                                                  │
│     Repete pwosesis pou chak mo                               │
│     Jiskaske fraz konplè                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

ENPÒTAN: ChatGPT PA "konprann" vrèman
Li jis predi ki mo ki pi pwobab pou swiv!
```

---

## Chapit 9: Computer Vision

### Ki Sa Computer Vision Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│              COMPUTER VISION                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  = AI ki ka "wè" ak konprann imaj/videyo                      │
│                                                                 │
│  DEFI:                                                          │
│  Pou konpitè, imaj = jis piksel (nimewo)                      │
│  Pa gen konsèp "chat" oswa "machin"                           │
│                                                                 │
│  COMPUTER VISION fè konpitè:                                   │
│  • Rekonèt objè                                               │
│  • Konprann sèn                                               │
│  • Swiv mouvman                                               │
│  • Detekte emosyon                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Aplikasyon Computer Vision

```
1. REKONESANS FIGI
   ├── Face ID (iPhone)
   ├── Facebook tag foto
   └── Sekirite/Siveyan

2. MACHIN OTONÒM
   ├── Tesla Autopilot
   ├── Waymo
   └── Detekte wout, moun, siy

3. MEDIKAL
   ├── Li X-ray, MRI
   ├── Detekte kansè
   └── Analiz selil

4. AGRIKILTI
   ├── Detekte maladi plant
   ├── Konte fwi
   └── Siveye jaden ak drone

5. RETAIL
   ├── Amazon Go (magazen san caissier)
   ├── Inventory tracking
   └── Analiz konpòtman kliyan

6. SEKIRITE
   ├── Detekte aktivite sispèk
   ├── Konte moun
   └── Rekonesans plak machin
```

---

## Chapit 10: AI Jeneratif

### Ki Sa AI Jeneratif Ye?

```
┌─────────────────────────────────────────────────────────────────┐
│              AI JENERATIF (Generative AI)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  = AI ki KREYE nouvo kontni                                   │
│                                                                 │
│  PA jis analize oswa klasifye                                 │
│  Men JENERE:                                                   │
│  • Tèks nouvo                                                 │
│  • Imaj nouvo                                                 │
│  • Mizik nouvo                                                │
│  • Kòd nouvo                                                  │
│  • Videyo nouvo                                               │
│                                                                 │
│  REVOLISYON 2022-2024!                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

### Tip AI Jeneratif

```
1. TÈKS (LLMs - Large Language Models)
┌─────────────────────────────────────────┐
│  ChatGPT, Claude, Gemini                │
│  • Ekri atik, imel, kòd                │
│  • Rezime, tradui, eksplike            │
│  • Konvèsasyon natirèl                 │
└─────────────────────────────────────────┘

2. IMAJ (Diffusion Models)
┌─────────────────────────────────────────┐
│  Midjourney, DALL-E, Stable Diffusion  │
│  • Kreye art de deskripyon             │
│  • Edit foto egzistan                  │
│  • Stil artistik                       │
└─────────────────────────────────────────┘

3. VIDEYO
┌─────────────────────────────────────────┐
│  Runway, Pika, Sora (OpenAI)           │
│  • Videyo de tèks                      │
│  • Animasyon                           │
│  • Efè spesyal                         │
└─────────────────────────────────────────┘

4. ODYO/MIZIK
┌─────────────────────────────────────────┐
│  Suno, Udio, ElevenLabs                │
│  • Kreye mizik orijinal                │
│  • Clone vwa                           │
│  • Text-to-speech reyalis              │
└─────────────────────────────────────────┘

5. KÒD
┌─────────────────────────────────────────┐
│  GitHub Copilot, Cursor                │
│  • Ekri kòd de deskripyon              │
│  • Konplete kòd                        │
│  • Debug ak eksplike                   │
└─────────────────────────────────────────┘
```

---

### Kijan Imaj AI Fonksyone

```
DIFFUSION MODELS (Midjourney, DALL-E):

PWOSESIS:
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ENTRÈNMAN (Forward):                                          │
│  Pran imaj reyèl → Ajoute bri (noise) piti piti              │
│  Jiskaske imaj vin bri total                                  │
│                                                                 │
│  Imaj klè → ░░░ → ▒▒▒ → ▓▓▓ → Bri total                      │
│                                                                 │
│  JENERASYON (Reverse):                                         │
│  Kòmanse ak bri → Retire bri piti piti                       │
│  Gide pa prompt (deskripyon)                                  │
│                                                                 │
│  Bri total → ▓▓▓ → ▒▒▒ → ░░░ → Imaj klè!                     │
│                                                                 │
│  PROMPT: "yon chat sou lalizn"                                │
│  Guide retire bri pou fè... yon chat sou lalizn!             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

*Pwochen Nivo: Metrize ak Bati ak AI*
