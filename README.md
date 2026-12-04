<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1f1f1f,100:00db92&amp;height=220&amp;section=header&amp;text=CASPER%20SVELTE%20UI&amp;fontSize=42&amp;fontColor=f5f5f5&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Built%20to%20create.%20Made%20to%20reuse.&amp;descAlignY=60&amp;descSize=18" alt="Casper Svelte UI — Built to create. Made to reuse." width="100%" />

  <p>A personal collection of Svelte components, built one idea at a time.</p>

  <img src="https://img.shields.io/badge/Svelte-1f1f1f?style=for-the-badge&amp;logo=svelte&amp;logoColor=00db92" alt="Svelte" />
  <img src="https://img.shields.io/badge/TypeScript-1f1f1f?style=for-the-badge&amp;logo=typescript&amp;logoColor=00db92" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Bun-1f1f1f?style=for-the-badge&amp;logo=bun&amp;logoColor=00db92" alt="Bun" />
  <img src="https://img.shields.io/badge/Status-Work_in_progress-1f1f1f?style=for-the-badge&amp;labelColor=00db92&amp;color=1f1f1f" alt="Status: work in progress" />

  <br />
  <sub>Thoughtful components. Room to experiment. Always learning.</sub>
</div>

<br />

## The idea

Casper Svelte UI is a growing collection of reusable components for Svelte projects. It's a place to explore Svelte, build things I'd like to use, and gradually turn those ideas into a library others can use too.

The project is in its early stages. Components, APIs and package details can change as the library takes shape.

## Explore the project

The library and its playground live together:

| Location | Purpose |
| :--- | :--- |
| `src/lib` | Library components and their public exports |
| `src/routes` | SvelteKit playground for previewing and documenting components |
| `src/lib/index.ts` | Entry point for the library's exports |

The playground uses SvelteKit; the aim is to keep the shared components usable in plain Svelte projects too.

## Get started

Clone the repository, enter the project folder, and run:

```sh
# Install dependencies
bun install

# Install Chromium for browser-based tests
bunx playwright install chromium

# Start the playground
bun run dev
```

Open the local address printed in your terminal. Chromium is installed on your machine, not committed to the repository. A different machine or CI runner needs its own compatible browser installation.

## Command centre

| Command | What it does |
| :--- | :--- |
| `bun run dev` | Start the development playground |
| `bun run check` | Check Svelte and TypeScript |
| `bun run lint` | Check formatting and lint rules |
| `bun run format` | Format project files |
| `bun run test:unit` | Run Vitest in watch mode |
| `bun run test:e2e` | Install Playwright browsers and run end-to-end tests |
| `bun run test` | Run Vitest once, then end-to-end tests |
| `bun run prepack` | Prepare the library package and check it with publint |
| `bun run build` | Build the playground and prepare the library package |
| `bun run preview` | Preview the production playground locally |

The generated `test:e2e` script runs `playwright install` without a browser name, so it may download additional browsers. The generated `test` script currently calls npm internally, even when invoked with Bun.

## Testing

Vitest is configured for unit tests and Svelte component tests; Playwright handles end-to-end tests. The project includes generated example tests to explore as the library grows.

## Package status

The library is not presented here as a published package yet. Before publishing, the package name in `package.json` still needs to be reviewed, along with the exports and installation instructions. The current package name is `svelte-components`; the repository name is `casper-svelte-ui`.

## Licence

[MIT](LICENSE) © 2026 Casper van Gameren. The copyright and licence notices must be retained when distributing copies or substantial portions of the software.

## The toolkit

[Svelte](https://svelte.dev/) · [TypeScript](https://www.typescriptlang.org/) · [Bun](https://bun.sh/) · [Tailwind CSS](https://tailwindcss.com/) · [Vitest](https://vitest.dev/) · [Playwright](https://playwright.dev/) · [Svelte packaging](https://svelte.dev/docs/kit/packaging)

---

<div align="center">
  <sub>Designed with curiosity. Built to keep growing.</sub>
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:00db92,100:1f1f1f&amp;height=100&amp;section=footer" alt="" width="100%" />
</div>
