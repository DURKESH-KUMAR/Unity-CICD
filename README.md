# Unity CI/CD with GitHub Actions

> A sample Unity project that is built automatically by GitHub Actions on every push.

The Unity app is deliberately simple, a number with increase and decrease buttons, so the focus stays on the build pipeline.

## How the pipeline works

1. A push starts the workflow.
2. The repository is checked out with Git LFS, and Unity's `Library` folder is restored from cache.
3. [GameCI](https://game.ci/) builds the project for **StandaloneWindows**.
4. The build is uploaded as an artifact named `Build-StandaloneWindows`.

## Files

- `.github/workflows/Build.yml` - the build workflow
- `Assets/Scripts/ValueController.cs` - counter logic
- `Assets/Scenes/CICD.unity` - sample scene
- `Unity-CICD.docx` - project document

## Setting up the pipeline

Fork the repository, then add these under **Settings > Secrets and variables > Actions**:

| Secret | Value |
| --- | --- |
| `UNITY_LICENSE` | Contents of your Unity licence file (`.ulf`) |
| `UNITY_EMAIL` | Unity account email |
| `UNITY_PASSWORD` | Unity account password |

Push a commit, open the **Actions** tab, and download the build from the finished run. Never commit the licence file itself.

To build for more platforms, add them to `targetPlatform` in the workflow, for example `Android` or `WebGL`.

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/Unity-CICD.git
cd Unity-CICD
```

1. Install Unity **6000.3.18f1** through Unity Hub.
2. In Unity Hub choose **Add project from disk** and select the project folder.
3. Open `Assets/Scenes/CICD.unity` and press **Play**.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
