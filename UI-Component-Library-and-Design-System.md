# UI Component Library & Design System

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/components/ui/badge.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/ui/badge.tsx)
- [src/components/ui/button.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/ui/button.tsx)
- [src/components/ui/card.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/ui/card.tsx)
- [src/components/ui/command.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/ui/command.tsx)
- [src/components/ui/dialog.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/ui/dialog.tsx)
- [src/components/ui/select.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/ui/select.tsx)
- [src/components/ui/tabs.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/ui/tabs.tsx)
- [src/components/ui/toast.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/ui/toast.tsx)
- [src/hooks/use-toast.ts](https://github.com/hvantoan/vt-voice/blob/main/src/hooks/use-toast.ts)
- [src/index.css](https://github.com/hvantoan/vt-voice/blob/main/src/index.css)
- [tailwind.config.js](https://github.com/hvantoan/vt-voice/blob/main/tailwind.config.js)

</details>



### Purpose and Scope
This section details the UI component library, design tokens, and styling architecture used across the React 19 frontend of `vt-voice`. The application uses **shadcn/ui** patterns built on top of **Radix UI** unstyled accessibility primitives, styled with **Tailwind CSS** and managed via custom design guidelines tailored for Windows 11 Fluent design (acrylic blur effects, dark mode preference, and compact desktop layouts).

Sources: `tailwind.config.js:1-80`[], `src/index.css:1-103`[]

---

### Tailwind Theme Tokens & Design Guidelines

The visual style is anchored in a dark-mode-first configuration (`color-scheme: dark`) defined in `src/index.css` and extended via `tailwind.config.js`. It defines semantic color tokens mapped to CSS custom properties (`--background`, `--primary`, `--secondary`, etc.), custom radii (`--radius`, `--radius-xl`), and system-native typography.

#### Semantic Color Tokens and Typography
- **Primary & Accent**: Emerald-inspired greens (`--primary: 158 64% 52%`) used for primary call-to-actions, active states, and focus rings.
- **Surface & Glassmorphism**: Obsidian palette combined with Windows 11 Acrylic blur classes (`.win11-acrylic`, `.win11-pill`) for overlay windows and floating panels (`src/index.css:71-86`[]).
- **Typography**: Uses `'Plus Jakarta Sans'` for UI text and `'JetBrains Mono'` for hotkeys, badges, and tabular numbers (`tailwind.config.js:73-76`[]).

#### Natural Language to Code Entity Space: Design Tokens & Styling
```mermaid
graph TD
    A["Natural Language Concept"] --> B["Code Entity / Configuration"]
    
    subgraph "Design Space"
        N1["Windows 11 Acrylic Blur Effect"]
        N2["Primary Accent Color"]
        N3["UI Sans Font Family"]
        N4["Mono Hotkey Badge Font"]
    end
    
    subgraph "Code Entity Space"
        C1[".win11-acrylic in src/index.css:71-78"]
        C2["--primary in src/index.css:19-21"]
        C3["Plus Jakarta Sans in tailwind.config.js:74"]
        C4["JetBrains Mono in tailwind.config.js:75"]
    end
    
    N1 --> C1
    N2 --> C2
    N3 --> C3
    N4 --> C4
```
Sources: `tailwind.config.js:1-80`[], `src/index.css:1-103`[]

---

### Core UI Primitives (`src/components/ui`)

The UI library consists of modular, accessible components wrapping Radix primitives and styled using `class-variance-authority` (`cva`) and a utility `cn()` helper function.

| Component File | Underlying Primitive | Key Variants / Features |
| -------------- | -------------------- | ------------------------ |
| `src/components/ui/button.tsx`[] | `@radix-ui/react-slot` | `default`, `destructive`, `outline`, `secondary`, `ghost`, `link` variants with `cva` |
| `src/components/ui/dialog.tsx`[] | `@radix-ui/react-dialog` | Modal dialogs with acrylic backdrop blur (`.win11-acrylic`), animation states |
| `src/components/ui/command.tsx`[] | `cmdk` + Dialog | Command palette search interface with command groups and shortcuts |
| `src/components/ui/card.tsx`[] | `HTMLDivElement` | Modular card container (`Card`, `CardHeader`, `CardTitle`, `CardContent`, `CardFooter`) |
| `src/components/ui/badge.tsx`[] | `HTMLDivElement` | `default`, `secondary`, `destructive`, `outline`, `mono`, `hotkey` variants |
| `src/components/ui/select.tsx`[] | `@radix-ui/react-select` | Dropdown select with scrolling viewports and check indicators |
| `src/components/ui/tabs.tsx`[] | `@radix-ui/react-tabs` | Segmented control and tabbed panels (`Tabs`, `TabsList`, `TabsTrigger`, `TabsContent`) |

#### Button Component Implementation Pattern
Buttons use `cva` to manage sizing (`sm`, `default`, `lg`, `icon`) and visual variants. They support the `asChild` prop via Radix `Slot` for polymorphic element rendering (`src/components/ui/button.tsx:7-46`[]).

Sources: `src/components/ui/button.tsx:1-58`[], `src/components/ui/dialog.tsx:1-120`[], `src/components/ui/command.tsx:1-153`[], `src/components/ui/card.tsx:1-80`[], `src/components/ui/badge.tsx:1-39`[], `src/components/ui/select.tsx:1-158`[], `src/components/ui/tabs.tsx:1-54`[]

---

### Toast Notification System

The toast notification system combines Radix Toast primitives (`src/components/ui/toast.tsx`) with an imperative React hook and state reducer (`src/hooks/use-toast.ts`).

#### Architecture and Data Flow
1. **Imperative Trigger**: Calling `toast({ title, description, variant })` generates a unique incrementing ID and dispatches an `ADD_TOAST` action (`src/hooks/use-toast.ts:30-33,145-165`[]).
2. **State Management**: The global memory state (`memoryState`) maintains an active toast list limited by `TOAST_LIMIT = 1` (`src/hooks/use-toast.ts:11,134`[]). Listeners subscribe components to state updates (`src/hooks/use-toast.ts:132-141`[]).
3. **Auto-Dismissal & Cleanup**: Dismissing a toast triggers `addToRemoveQueue`, scheduling a removal timer (`src/hooks/use-toast.ts:61-75,93-117`[]).
4. **Presentation**: `ToastViewport` positions notifications at the top or bottom-right of the window with acrylic backdrop styling (`src/components/ui/toast.tsx:10-22,26-41`[]).

#### Natural Language to Code Entity Space: Toast Notification Flow
```mermaid
graph TD
    A["Natural Language Concept"] --> B["Code Entity / Function"]
    
    subgraph "Natural Language Space"
        NL1["Trigger Notification Popup"]
        NL2["State Dispatcher & Reducer"]
        NL3["Render Toast UI Component"]
    end
    
    subgraph "Code Entity Space"
        CE1["toast() function in src/hooks/use-toast.ts:145"]
        CE2["reducer() in src/hooks/use-toast.ts:77"]
        CE3["Toast component in src/components/ui/toast.tsx:43"]
    end
    
    NL1 --> CE1
    NL2 --> CE2
    NL3 --> CE3
```
Sources: `src/components/ui/toast.tsx:1-130`[], `src/hooks/use-toast.ts:1-194`[]

---
