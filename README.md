# IntelliAssist AI - Product Lifecycle Dashboard

An interactive data visualization dashboard built with [ECharts](https://echarts.apache.org/) that maps the full AI product development lifecycle for **IntelliAssist AI**, an enterprise AI assistant platform.

## Features

- **5 dashboard views** covering performance, architecture, capabilities, flow, and team/budget
- **10+ chart types**: Line, Bar, Gantt, Tree, Sunburst, Heatmap, Radar, Gauge, Circular Graph, Sankey, Scatter/Bubble, Force Network
- **Dark/Light theme** toggle with persistent color adaptation
- **Live data simulation** for real-time visual updates
- **Card flip** to view raw data tables behind each chart
- **Export charts** as PNG images
- **Node click** deep-dive modal for interactive exploration
- **Staggered card animations** and glassmorphism UI

## Charts Overview

### Overview & Performance
- **Model Performance Evolution** — Accuracy, latency, and user adoption across versions v1.0–v3.0
- **Project Lifecycle Timeline** — Gantt-style visualization of 8 development phases

### Lifecycle Architecture
- **AI Product Lifecycle Hierarchy** — Toggle between Tree and Sunburst views of the full architecture

### Capabilities & Usage
- **Weekly Traffic Heatmap** — Server load by day and hour
- **AI Competency Radar** — Evolution of reasoning, code gen, NLP, context, and multilingual scores
- **System Health & Readiness** — Real-time gauge showing deployment readiness

### Dependencies & Flow
- **Phase Dependency Graph** — Circular graph of phase dependencies with feedback loop
- **Process Value Flow (Sankey)** — Value throughput across development stages

### Team & Budget
- **Budget vs Impact Allocation** — Bubble chart mapping team size, budget, and impact
- **Team Collaboration Network** — Force-directed graph of cross-functional team roles

## Tech Stack

- **ECharts 5.5.0** — Charting library
- **Google Fonts (Outfit)** — Typography
- **Vanilla JS** — No framework dependencies
- **CSS Custom Properties** — Theming and animations

## Usage

Open `index.html` in any modern browser. No build step required.

```
