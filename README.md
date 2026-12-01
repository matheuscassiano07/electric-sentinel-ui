<p align="center">
  <img src=".github/capa.svg" width="100%" alt="Sentinela Elétrico: dashboard de intensidade de carbono" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=white&labelColor=000000" alt="HTML5" />
  <img src="https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white&labelColor=000000" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Chart.js-000000?style=for-the-badge&logo=chartdotjs&logoColor=white&labelColor=000000" alt="Chart.js" />
  <img src="https://img.shields.io/badge/TypeScript-000000?style=for-the-badge&logo=typescript&logoColor=white&labelColor=000000" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-000000?style=for-the-badge&logo=react&logoColor=white&labelColor=000000" alt="React" />
</p>

## Sobre
Protótipo de interface do Sentinela Elétrico, um dashboard para acompanhar a intensidade de carbono da energia elétrica e receber alertas preditivos. Todos os dados são simulados no front-end, sem backend. O foco é o design da interface em tema escuro.

## O que ele faz
- Tela de dashboard com intensidade de carbono atual (gCO₂eq/kWh), alerta de pico previsto e tendência de 24 horas
- Gráfico de linha com o histórico de intensidade das últimas 24 horas (Chart.js)
- Tela de relatórios gerados por IA, com texto de exemplo
- Tela de configurações com alerta por e-mail e limite de intensidade, guardados em memória
- Navegação lateral entre as três telas

## Tecnologias
| Camada | Ferramentas |
|---|---|
| Versão em uso (`index.html`) | HTML, CSS e JavaScript puros, Chart.js e Feather Icons por CDN |
| Versão anterior (`src/`) | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Recharts |

## Como rodar
A versão ativa é estática e não precisa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
npx serve .
```

Os scripts do Vite (`npm install` e `npm run dev`) só se aplicam à versão React em `src/`, que foi deixada de lado em um commit de volta ao JavaScript puro e não é carregada pelo `index.html` atual.

## Estrutura
```
index.html, style.css, app.js   versão ativa em JavaScript puro, com dados simulados
src/                            versão React com shadcn/ui (Dashboard, Reports, Settings)
```

---
<sub>Feito por <a href="https://github.com/matheuscassiano07">Matheus Cassiano</a> · <a href="https://linkedin.com/in/matheus-cassiano-">LinkedIn</a></sub>
