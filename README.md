# RoadMap

# 📅 Piano di 1 settimana – Preparazione React + TypeScript Interview

### 🔹 Giorno 1 – Fondamenta TypeScript

- **Teoria (30 min)**:
    - Types vs Interfaces, utility types (`Pick`, `Omit`, `Partial`).
    - Union, discriminated union, `never`.
- **Pratica (60 min)**:
    - Scrivi funzioni `pickByType`, `assertNever`, `useLocalStorage<T>`.
- **Risorsa**: [CoderPad – domande TS](https://coderpad.io/interview-questions/typescript-interview-questions/?utm_source=chatgpt.com).
- **Output**: file TS con almeno 3 funzioni generiche.

---

### 🔹 Giorno 2 – Componenti base

- **Teoria (20 min)**:
    - Props tipate, controlled vs uncontrolled.
    - `useState`, `useEffect`, idempotenza.
- **Pratica (90 min)**:
    - Counter controllato/non-controllato.
    - Form login con validazione tipata.
- **Risorsa**: [Corso React + TS di Manuel Ricci](https://www.manuelricci.com/corsi-gratuiti-programmazione/corso-react-e-typescript?utm_source=chatgpt.com).
- **Output**: 2 componenti pronti con accessibilità (aria-*) e tipi stretti.

---

### 🔹 Giorno 3 – Stato e fetch

- **Teoria (20 min)**:
    - Custom hooks, cancellazione fetch, debouncing.
- **Pratica (90 min)**:
    - Implementa `useUsers(query)` con `AbortController`.
    - Aggiungi debounce 300ms.
- **Risorsa**: [GreatFrontend – esercizi React](https://www.greatfrontend.com/questions/react-interview-questions?utm_source=chatgpt.com).
- **Output**: hook robusto che evita memory leaks.

---

### 🔹 Giorno 4 – Stato globale

- **Teoria (20 min)**:
    - `useReducer`, Context API, persistenza in `localStorage`.
- **Pratica (90 min)**:
    - Implementa `ThemeProvider` (`light | dark | system`).
    - Gestisci SSR-safe (no hydration mismatch).
- **Output**: contesto globale tipato e persistente.

---

### 🔹 Giorno 5 – Performance & advanced React

- **Teoria (30 min)**:
    - Virtualizzazione liste, memo, `useCallback`.
- **Pratica (90 min)**:
    - VirtualList (10k items).
    - TodoList ottimizzata con `React.memo` e handler stabili.
- **Output**: lista che scrolla senza lag, con profiling ottimizzato.

---

### 🔹 Giorno 6 – Routing + Error handling

- **Teoria (20 min)**:
    - React Router v6 guards, Suspense & Error Boundaries.
- **Pratica (90 min)**:
    - `ProtectedRoute` tipata (ruoli `user | admin`).
    - `createResource` + ErrorBoundary con fallback.
- **Output**: esempio di app con route protetta + Suspense.

---

### 🔹 Giorno 7 – Testing + Mock Interview

- **Teoria (30 min)**:
    - Testing Library: `getByRole`, `fireEvent`, `userEvent`.
- **Pratica (90 min)**:
    - Testa `Counter` (controllato/non).
    - Testa `LoginForm` (errori, submit valido).
- **Simulazione (30 min)**:
    - 1 esercizio TS (es: pickByType).
    - 1 esercizio React (es: VirtualList o Context).
    - Cronometra 40 min, spiega a voce ogni step.
- **Output**: suite di test + simulazione colloquio.