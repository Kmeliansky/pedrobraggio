# 🎯 Design System - Kangoo Digital

## 📌 Fundamentos

Este design system define padrões visuais e tipográficos para garantir consistência, legibilidade e escalabilidade na interface.

---

# 🎨 Cores

## 🟡 Primary
Usada em ações principais, CTAs, links e elementos interativos (≈10% da interface)

| Nome        | Hex       |
|------------|----------|
| Lightest   | #FCF0BD  |
| Light      | #F2DA79  |
| Default    | #EEBF00  |
| Medium     | #CC9900  |
| Dark       | #996600  |

---

## 🔵 Secondary
Apoio visual, fundos, números, ilustrações e componentes

| Nome        | Hex       |
|------------|----------|
| Lightest   | #3D90CC  |
| Light      | #1F6699  |
| Default    | #08395C  |
| Medium     | #072F4D  |
| Dark       | #011D33  |

---

## ⚫ Gray
Base estrutural do sistema (≈60% da interface)

### Escala principal
| Nível | Hex       |
|------|----------|
| 950  | #0C111D  |
| 900  | #101828  |
| 800  | #182230  |
| 700  | #344054  |
| 600  | #475467  |
| 500  | #667085  |
| 400  | #98A2B3  |
| 300  | #D0D5DD  |
| 200  | #EAECF0  |
| 100  | #F2F4F7  |

---

# 🔤 Tipografia

## Font Family

- **Primary:** Roboto Condensed
- **Uso:** títulos, corpo, interfaces

```css
--font-family-01: "Roboto Condensed";
--font-family-02: "Roboto Condensed";

| Token          | Size | Weight | Line Height |
| -------------- | ---- | ------ | ----------- |
| text-heading-1 | 64px | 700    | 120%        |
| text-heading-2 | 56px | 700    | 120%        |
| text-heading-3 | 48px | 700    | 120%        |
| text-heading-4 | 40px | 700    | 120%        |
| text-heading-5 | 32px | 700    | 120%        |
| text-heading-6 | 24px | 700    | 120%        |


| Token                 | Size | Weight | Line Height |
| --------------------- | ---- | ------ | ----------- |
| text-body-18-bold     | 18px | 700    | 140%        |
| text-body-18-semibold | 18px | 600    | 140%        |
| text-body-18-medium   | 18px | 500    | 140%        |
| text-body-18-regular  | 18px | 400    | 140%        |
| text-body-16-bold     | 16px | 700    | 140%        |
| text-body-16-semibold | 16px | 600    | 140%        |
| text-body-16-medium   | 16px | 500    | 140%        |
| text-body-16-regular  | 16px | 400    | 140%        |
| text-body-14-bold     | 14px | 700    | 140%        |
| text-body-14-semibold | 14px | 600    | 140%        |
| text-body-14-medium   | 14px | 500    | 140%        |
| text-body-14-regular  | 14px | 400    | 140%        |
| text-body-12-bold     | 12px | 700    | 140%        |
| text-body-12-semibold | 12px | 600    | 140%        |
| text-body-12-medium   | 12px | 500    | 140%        |
| text-body-12-regular  | 12px | 400    | 140%        |


## 📏 Regras de tipografia

- **Parágrafos (conteúdo principal)**  
  Usar `text-body-18-regular`

- **Cards (resumos, previews, UI compacta)**  
  Usar `text-body-14-regular`

- **Links e textos funcionais (botões, labels, navegação)**  
  Usar `text-body-12-semibold`