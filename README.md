# Container Booking

A web app for booking space in shared shipping containers. Shippers pick a departure, see which slots inside the container are still free on an interactive 3D model, choose palletised or non-standard cargo, and get a PDF invoice for the booking.

**Live demo:** https://sviatoslavgladyshev.github.io/container-booking/

## Features

- **Departure calendar:** browse upcoming containers by month, with route, departure date, delivery deadline and remaining capacity
- **3D container view:** a Three.js model of the container (loaded from OBJ/MTL) next to a slot grid showing free and taken space
- **Cargo modes:** palletised or non-standard cargo
- **Checkout and invoice:** a purchase dialog with form validation and an invoice generated as a PDF in the browser
- **Three languages:** English, Russian and Chinese, switchable at any time

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), Three.js with React Three Fiber, react-hook-form with Zod, i18next, jsPDF and html2canvas.

## Project layout

```
src/components/ContainerDashboard.tsx      Main booking screen and 3D container
src/components/ContainerSlot.tsx           One bookable slot
src/components/ContainerVisualization.tsx  Slot grid
src/components/CargoModeSelector.tsx       Palletised / non-standard cargo
src/components/PurchaseModal.tsx           Checkout form
src/components/InvoiceDocument.tsx         Invoice layout
src/lib/pdfGenerator.ts                    PDF export
src/lib/i18n.ts                            Translations (en, ru, zh)
```

## Running locally

```bash
npm install
npm run dev      # http://localhost:8080/container-booking/
npm run build
```
