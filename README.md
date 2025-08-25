# 🎬 Cinemateket – Mobil løsning (Case-opgave)

Dette repository dokumenterer min analyse af, hvordan et grafisk design (fra Figma) kan omsættes til en funktionel frontend-løsning.  
Formålet er at have et klart fundament, inden implementationen starter.

---

## 📌 Antagelser
- Udgangspunktet er **kun Figma-design** (ingen eksisterende kode)
- **Backend & API** er allerede valgt og leverer data
- Mit fokus: omsætning af UI til en **responsiv og tilgængelig frontend**

---

## 🔍 Analyse af designet

### Views & flows
- **Forside / landing page**
- **Filmside & serier**
- **Nyhedsbrev-tilmelding**
- **Navigation (header) og footer**
- Responsive versioner: desktop, tablet, mobil

### Design tokens
- **Farver:** Primær (#000000), Sekundær (#FFFFFF), Accent (#E00000)
- **Typografi:** Headline 25px Medium, Body 15px Regular
- **Spacing:** 8 / 16 / 24 px
- **Andre:** radius (små hjørner), simple skygger, z-index-lag til overlays

### UI-komponenter
- **FilmCard** → billede, titel, tid, sted
- **ProgramList** → kort + dato-vælger
- **Navigation/Header** → logo, links, søg
- **Footer** → kontakt, sociale medier
- **NewsletterForm** → input + CTA + tilstande
- **Knapper & dropdowns**

### States & interaktion
- **Buttons:** normal, hover, disabled
- **Inputs:** default, focus, error
- **Empty states:** “Ingen forestillinger i dag”
- **Loading:** spinner/skeleton
- **Animationer:** fx “pil opløses ved scroll”

### Indholdstyper (datamodel-udkast)
```yaml
Film:
  title: string
  image: url
  time: datetime
  location: string
  description: string

Serie:
  title: string
  films: Film[]

Event:
  title: string
  image: url
  time: datetime
  location: string

Newsletter:
  name: string
  email: string
