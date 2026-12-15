# React concepts explorer

A TypeScript and Vite learning exercise. Choose a topic to display its explanation and code example.

## Read the interaction

[App.tsx](src/App.tsx) composes the header, concept cards and examples. In [Examples.tsx](src/components/Examples.tsx), the selected topic is typed as a key of [EXAMPLES](src/data.ts). With no selection the component displays a prompt. Clicking a tab changes local state and selects the matching content.

Compare [Tabs](src/components/Tabs.tsx) and [TabButton](src/components/TabButton.tsx) to see how the container and the individual buttons share responsibilities.

## Local commands

- `npm ci` installs the locked dependencies.
- `npm run dev` starts Vite.
- `npm run lint` runs ESLint.
- `npm run build` runs the TypeScript build and then bundles the application.

Other branches contain separate learning exercises.
