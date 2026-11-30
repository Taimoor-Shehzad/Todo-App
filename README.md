# Todo App

A cross-platform productivity application for creating, editing, completing, and deleting todos. Built with Expo and React Native, it uses Convex for real-time cloud data and NativeWind/Tailwind CSS for a polished, responsive interface.

The app currently supports Android, iOS, and web targets from one Expo Router codebase.

## Features

- Create new todo items
- Toggle tasks between active and completed
- Edit task text inline
- Delete individual tasks with confirmation
- Clear all tasks from the settings page
- View total, completed, and active task counts
- Real-time todo updates through Convex
- Light and dark themes
- Theme preference persistence with AsyncStorage
- Loading and empty states
- Bottom-tab navigation
- Responsive React Native UI with gradients and Expo Vector Icons

## Tech Stack

| Technology | Purpose |
|---|---|
| Expo | React Native application tooling |
| React Native | Native UI framework |
| React 19 | Component rendering |
| TypeScript | Static application typing |
| Expo Router | File-based navigation |
| Convex | Cloud database and real-time queries/mutations |
| NativeWind | Tailwind-style React Native styling |
| Tailwind CSS | Utility styling configuration |
| AsyncStorage | Local persistence of theme preferences |
| Expo Linear Gradient | Gradient backgrounds and controls |
| Expo Vector Icons | Application icons |

## Supported Platforms

- Android
- iOS
- Web

The Expo configuration enables edge-to-edge Android UI, tablet support on iOS, and static web output.

## Project Structure

```text
Todo-App/
├── app/
│   ├── (tabs)/
│   │   ├── _layout.tsx       # Bottom-tab navigation
│   │   ├── index.tsx         # Todo list and editing screen
│   │   └── settings.tsx      # Progress, preferences, and danger zone
│   └── _layout.tsx           # Convex and theme providers
├── assets/
│   ├── images/               # Icons, splash, and app assets
│   └── styles/               # Shared screen styles
├── components/
│   ├── DangerZone.tsx        # Clear-all action
│   ├── EmptyState.tsx        # Empty todo list UI
│   ├── Header.tsx            # Home screen header
│   ├── LoadingSpinner.tsx    # Loading state
│   ├── Prefrences.tsx        # Theme preferences
│   ├── ProgressStats.tsx     # Todo statistics
│   └── TodoInput.tsx         # New-todo input
├── convex/
│   ├── _generated/           # Generated Convex API and types
│   ├── schema.ts             # Convex database schema
│   └── todos.ts              # Todo queries and mutations
├── hooks/
│   └── useTheme.tsx          # Theme provider and context hook
├── app.json                  # Expo application configuration
├── babel.config.js
├── metro.config.js
├── tailwind.config.js
├── global.css
├── tsconfig.json
├── package.json
└── package-lock.json
```

## Prerequisites

Install the following before running the project:

- [Node.js](https://nodejs.org/) 18 or later
- npm
- A [Convex](https://www.convex.dev/) account
- Expo Go or an Android/iOS simulator/emulator

For web development, a modern browser is sufficient.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Taimoor-Shehzad/Todo-App.git
cd Todo-App
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Convex

Start the Convex development workflow:

```bash
npx convex dev
```

The first run may ask you to log in or create a Convex project. Convex will configure the project and provide an environment variable for the Expo client.

Create or update `.env.local` if necessary:

```env
EXPO_PUBLIC_CONVEX_URL=https://your-project.convex.cloud
```

Do not add real credentials or deployment configuration to source control.

## Running the App

Start the Expo development server:

```bash
npm start
```

Then choose one of these platforms:

```bash
npm run android
npm run ios
npm run web
```

You can also run the Convex and Expo processes together from separate terminals:

```bash
# Terminal 1
npx convex dev

# Terminal 2
npm start
```

## Application Screens

### Todo List

The home screen displays all todos newest-first using `api.todos.getTodos`.

Users can:

- Enter a task in the input field
- Tap the checkbox to toggle completion
- Tap the pencil button to edit task text
- Save or cancel an inline edit
- Delete a task after confirming in an alert dialog

### Settings

The settings tab contains:

- A progress overview for total, completed, and active todos
- A light/dark theme preference
- A danger zone for deleting all todos

## Data Model

The Convex schema defines one table: `todos`.

```typescript
{
  text: string,
  isCompleted: boolean
}
```

The table is defined in `convex/schema.ts`. Todos are stored in Convex and returned in descending insertion order.

## Convex Functions

| Function | Type | Purpose |
|---|---|---|
| `todos.getTodos` | Query | Retrieve all todos, newest first |
| `todos.addTodo` | Mutation | Insert a todo with `isCompleted: false` |
| `todos.toggleTodo` | Mutation | Flip a todo's completion state |
| `todos.updateTodo` | Mutation | Update todo text |
| `todos.deleteTodo` | Mutation | Delete one todo by ID |
| `todos.clearAllTodos` | Mutation | Delete every todo |

Queries and mutations are used from React components through the generated Convex API:

```typescript
import { useMutation, useQuery } from "convex/react";
import { api } from "@/convex/_generated/api";

const todos = useQuery(api.todos.getTodos);
const addTodo = useMutation(api.todos.addTodo);
```

Convex automatically updates subscribed components when data changes.

## Theme Support

The app includes light and dark color schemes in `hooks/useTheme.tsx`.

- Theme state is available through `useTheme()`
- Theme colors are exposed through the `colors` object
- The selected mode is stored in AsyncStorage under `darkMode`
- The preference is restored when the app starts

Example:

```typescript
const { isDarkMode, toggleDarkMode, colors } = useTheme();
```

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Start the Expo development server |
| `npm run android` | Open the app on Android |
| `npm run ios` | Open the app on iOS |
| `npm run web` | Run the app in a browser |
| `npm run lint` | Run Expo ESLint checks |

## Linting

Run the configured lint check with:

```bash
npm run lint
```

Fix TypeScript and React Native issues before submitting a pull request.

## Environment Configuration

The application reads the following public Expo environment variable:

| Variable | Required | Description |
|---|---:|---|
| `EXPO_PUBLIC_CONVEX_URL` | Yes | Convex deployment URL used by the React client |

Restart the Expo development server after changing environment variables.

## Potential Improvements

- Add authentication and per-user todo collections
- Add due dates and reminders
- Add priorities and categories
- Add search and sorting controls
- Add undo support after deletion
- Add automated unit and end-to-end tests
- Add offline-first behavior and improved synchronization
- Improve `clearAllTodos` implementation for batch deletion
- Add an explicit LICENSE file

## Troubleshooting

### Convex data does not load

- Make sure `npx convex dev` is running
- Confirm `EXPO_PUBLIC_CONVEX_URL` is configured
- Restart Expo after changing the environment variable
- Verify that the Convex deployment is reachable

### The app cannot start

- Run `npm install` again
- Clear Expo caches with `npx expo start --clear`
- Confirm the Node.js version is supported
- Ensure an emulator, Expo Go client, or browser target is available

### Lint errors appear

Run:

```bash
npm run lint
```

Fix the reported files and rerun the command.

## Contributing

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Make your changes and run `npm run lint`.
4. Commit your work.
5. Push the branch and open a pull request.

Please keep changes small and include relevant test or verification steps in pull requests.

## Author

Created by [Taimoor Shehzad](https://github.com/Taimoor-Shehzad).

## License

No license file is currently included in this repository. All rights remain with the author until a license is explicitly added.
