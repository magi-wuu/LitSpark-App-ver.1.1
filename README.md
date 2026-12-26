# LitSpark — Intern Onboarding

LitSpark Youth is a nonprofit helping immigrant and ESL learners build English confidence. This app is built with **React Native, Expo, and TypeScript**.

## What you will work on

- Improve the quality and experience of reading exercises.
- Build guided writing exercises with drafts, revision, and helpful feedback.
- Create a learning journey with units, lessons, saved progress, and encouraging gamification.
- Improve UI and accessibility while keeping our navy, blue, yellow theme and chick mascot.

## Architecture: this repository is frontend only

This repo contains the app's screens, exercise content, UI components, and device-local progress. It does **not** contain our backend or external AI service.

```text
Reading / writing / learning journey → frontend in this repo
Chatbot / conversation bot → our separate backend → external AI service
```

**The chatbot and conversation bot are outside your internship scope. Ignore and do not edit `app/chat.tsx` or `app/conversation.tsx`.** You do not need backend access, AI keys, or chatbot testing to work on reading, writing, and the learning journey.

### Follow a lesson through the code

Expo Router uses files under `app/` as routes. The root layout provides shared state. After onboarding, `app/index.tsx` redirects to Home.

| If you want to change… | Start here |
| --- | --- |
| Navigation or tabs | `app/_layout.tsx`, `app/(tabs)/` and `app/unit/` |
| What learners see | `screens/HomeScreen.tsx`, `JourneyScreen.tsx` (Learn), `UnitScreen.tsx`, `PracticeScreen.tsx` and `ProfileScreen.tsx` in `screens/` |
| Guided exercises | `content/learningUnit.ts` holds the stories, questions, explanations and stable IDs. `components/UnitSupport.tsx` renders learning aids. |
| Standalone practice | `app/readingMod.tsx`, `app/components/`, `app/data/`, `app/types/`, `app/writing.tsx`, `content/writingPrompts.ts` and `app/esl/` |
| Progress and profile | `contexts/ProgressContext.tsx` and `contexts/UserProfileContext.tsx` expose saved state to screens. |
| Rules and persistence | `lib/journeyState.ts`, `lib/learningState.ts` and `lib/streak.ts` handle progression, rewards and streaks. `lib/localStore.ts` handles local storage. Test the rules in `tests/`. |
| Shared design | `components/`, `constants/theme.ts` and `assets/` |

**Example.** Open Learn → Asking for help. The unit screen reads the catalogue and presents a question. When the learner finishes reading, the progress context applies the journey rules and saves progress locally. Home and Learn reflect that change. Completing the same activity again should award no extra XP.

The [three guided units](docs/THREE_UNITS.md) cover asking for help, making plans and sharing an opinion. Each has reading, writing and review. Progress stays in that browser or on that device. Preserve saved IDs and use fictional examples. See [storage limitations](docs/RELIABILITY.md) and [streaks](docs/STREAKS_AND_ART.md).

## 1. Install requirements

Download **Node.js 22**, which includes npm and npx, and **Git** first. A code editor such as VS Code is recommended. Download links and platform requirements are listed in [requirements.json](requirements.json).

Open a terminal in the folder where you keep projects. Check that Node prints **v22.x.x** and that npm and Git each print a version. Accept your GitHub invitation if needed.

```sh
node -v
npm -v
git --version
git clone https://github.com/magi-wuu/LitSpark-App-ver.1.1.git
cd LitSpark-App-ver.1.1
```

Already cloned? Open your existing folder instead. From the folder containing `package.json`, run this once and again when the lockfile changes.

```sh
npm run setup
npm ls --depth=0
```

This command reads `requirements.json` and downloads all app packages declared in `package.json`, using the exact versions in `package-lock.json`. It installs Expo locally too, so you do not need a global Expo installation. `npm ci` is the equivalent direct package-install command.

**Node.js, Git, Xcode, and simulator runtimes are system tools: install them separately using the links in the requirements file.** The setup command installs project packages, not those system applications.

An Expo account is useful for shared builds and Expo services. You do not need an account just to start the app locally; ask your lead if team build access is needed.

## 2. Start the app

In the project folder's terminal, run:

```sh
npm start
```

Or use Expo directly:

```sh
npx expo start
```

Keep that terminal running. Press **`w`** to open the web version in your browser.

Finish onboarding with fictional details. Open **Learn → Asking for help** and check that the first story loads. In a second terminal in the same directory run `npm run typecheck` and `npm run test:reliability`. Both should exit successfully. Stop Expo with Ctrl+C.

If setup fails, check Node 22 first. If npm lists missing or invalid packages, rerun setup and share the first sanitized error with your lead. For a stale Metro cache try `npx expo start --clear`. Keep the lockfile. Ask before adding packages and commit both npm manifests together when dependencies change.

## 3. Run the iPhone simulator

The **iPhone simulator requires a Mac running macOS and Xcode**. Windows and Linux users can start with the web version or use an android simulator if you have that available to you.

1. Install Xcode from the Mac App Store and open it to finish its first-time setup.
2. Install an iOS Simulator runtime in Xcode's Settings → Components (called Platforms in some versions).
3. Open the simulator through Xcode → Open Developer Tool → Simulator and select an iPhone.
4. Run `npm start` or `npx expo start` in this project's terminal.
5. Press **`i`** in that running terminal to launch the app in the simulator.

This project uses Expo SDK 53. If Expo reports a client version mismatch, ask your lead for a compatible client or development build. Avoid upgrading the project just to match the newest Expo Go.

The Mac requirement applies to the simulator; a physical iPhone is a different testing option. See [Expo's simulator guide](https://docs.expo.dev/workflow/ios-simulator/) for setup help.

## Your first contribution

Pick one issue with your lead and agree on how to test it. Start with a clean working tree (`git status`). This example assumes you have permission to push branches and are editing Unit 1 feedback.

```sh
git switch main
git pull --ff-only origin main
git switch -c content/unit1-feedback
```

Make the edit, try the affected exercise, then run these commands. Substitute your actual file and branch.

```sh
npm run typecheck
npm run test:reliability
git diff
git add content/learningUnit.ts
git diff --cached
git commit -m "Clarify the Unit 1 reading explanation"
git push -u origin content/unit1-feedback
```

On GitHub choose **Compare & pull request**. Set base to `main` and compare to your branch. Link the issue, explain the learner benefit, list checks and include screenshots for UI changes. Click **Create pull request** and request a lead review. Push revisions to the same branch. A maintainer merges after approval and passing checks. Never push directly to `main`. If push access fails, ask the lead to check your invitation and permissions.

Read [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow, [the roadmap](docs/ROADMAP.md) for priorities, and [the exercise quality guide](docs/EXERCISE_QUALITY.md) before adding learning content.
