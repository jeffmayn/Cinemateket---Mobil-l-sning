# 🎬 Cinemateket – Mobil løsning (Case-opgave)

Dette repository dokumenterer min analyse af, hvordan et grafisk design (fra Figma) kan omsættes til en funktionel frontend-løsning.  
Formålet er at have et klart fundament, inden implementationen starter.

---

## 📌 Antagelser
- Udgangspunktet er **kun Figma-design** (ingen eksisterende kode)
- **Backend & API** er allerede valgt og leverer data
- Mit fokus: omsætning af UI til en **responsiv, tilgængelig og SEO-klar frontend**

---

## 🔍 Analyse af designet

### Views & flows
- **Forside / landing page**
- **Filmside & serier (inkl. Børnebiffen)**
- **Nyhedsbrev-tilmelding + confirmation-flow**
- **Navigation (header) og footer**
- Responsive versioner: desktop, tablet, mobil

### Design tokens
- **Farver:** Primær (#000000), Sekundær (#FFFFFF), Accent (#E00000)
- **Typografi:**  
  - Headline: Medium 25px  
  - Rubrik: Medium 15px  
  - Body: Regular 15px  
  - Knapper: ca. 15–20px afhængig af view  
- **Spacing:** 8 / 16 / 20 / 24 px (fx linjer 20px fra kanten, billeder med 16px margin)  
- **Andre:** radius (små hjørner), simple skygger, z-index-lag til overlays  
- **Billedforhold:** 3:2 på filmkort  

### UI-komponenter
- **FilmCard** → billede, titel, tid, sted (bruges på forside, lister, serier)  
- **ProgramList** → kort + dato-vælger  
- **Navigation/Header** → logo, links, søg  
- **Footer** → kontakt, sociale medier, links  
- **NewsletterForm** → input + CTA, tilstande (inactive, active, confirmation)  
- **Knapper & dropdowns**  

### States & interaktion
- **Buttons:** normal, hover, disabled  
- **Inputs:** default, focus, error  
- **Empty states:** fx “Ingen forestillinger i dag”  
- **Loading:** spinner/skeleton  
- **Animationer:**  
  - Pil opløses ved scroll  
  - Newsletter arrow peger op/ned afhængig af tilstand  
  - Hover på CTA flytter pilen mod højre  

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
