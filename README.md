# UFCI · Ciência e Inovação

Site da Universidade Federal de Ciência e Inovação do Rio de Janeiro, com animações que acompanham a rolagem da página.

Aula prática de Programação Web (Frontend) — CEFET/RJ, Uned Maria da Graça.

## Tecnologias

- Vite + React
- Tailwind CSS
- shadcn/ui (Button e Card)
- Motion (animações com `useScroll` e `useTransform`)
- Fonte Outfit (`@fontsource-variable/outfit`)

## Como rodar

```bash
npm install
npm run dev
```

Abra http://localhost:5173.

## Estrutura

```
src/
├── App.jsx
├── data.js
└── components/
    ├── Navbar.jsx
    ├── Apresentacao.jsx
    ├── Cena.jsx
    ├── Portal.jsx
    ├── Abertura.jsx
    ├── Mensagem.jsx
    ├── Sobre.jsx
    ├── Parceiros.jsx
    ├── Campi.jsx
    ├── CampusCard.jsx
    ├── Footer.jsx
    └── ui/
        ├── button.jsx
        └── card.jsx
```
