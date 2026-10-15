# Laurente Project — Activity 8 Flutter Web Starter

This repository is the Activity 8 starting point for the CampusEats project. It provides a responsive Flutter Web home page, a login UI, named routes, and reusable widgets.

> **Important:** The login page is a front-end demonstration only. It does not create accounts, verify real credentials, call a REST API, or store passwords. FastAPI and PostgreSQL are planned/future components, not implemented in this checkpoint.

## 1. Requirements

- Flutter SDK installed and available in the terminal (`flutter --version`)
- Google Chrome installed
- Visual Studio Code with the Flutter and Dart extensions (recommended)
- Git installed for the GitHub checkpoint

## 2. Run the web application

Open this project folder in VS Code. Choose **Terminal → New Terminal** and run:

```powershell
flutter doctor
flutter devices
flutter pub get
flutter run -d chrome
```

The app should open in Chrome. From the Home page, select **Log in** or **Get started** to open the Login page. The Login page validates the email and password fields locally and shows a notice explaining that backend authentication is not connected.

## 3. Project structure

```text
lib/
  main.dart
  app.dart
  screens/
    home_screen.dart
    login_screen.dart
  widgets/
    app_button.dart
    app_text_field.dart
  services/
    .gitkeep
  models/
    .gitkeep
  routes/
    .gitkeep
  constants/
    .gitkeep
test/
  widget_test.dart
web/
  index.html
  manifest.json
```

## 4. Planned technology stack and current status

| Component | Purpose | Status in Activity 8 |
|---|---|---|
| Flutter Web / Dart | User interface | Implemented as starter UI |
| REST API (for example, FastAPI) | Future server-side endpoints | Planned; not connected |
| PostgreSQL | Future persistent database | Planned; not connected |
| Git / GitHub | Version control and checkpoint | Must be verified with a real commit and push |

## 5. Test and analyze

Run these commands before the checkpoint:

```powershell
flutter analyze
flutter test
```

Resolve any reported errors before recording your evidence.

## 6. Git checkpoint

If this folder is already connected to your GitHub repository, preserve its `.git` directory. Check the current branch and status first:

```powershell
git status
 git branch --show-current
git remote -v
```

After reviewing the changes, stage and commit the files you intend to submit, then push your current branch. Example (use the branch shown by `git branch --show-current`):

```powershell
git add README.md pubspec.yaml lib test web/index.html web/manifest.json .gitignore analysis_options.yaml
git commit -m "Complete Activity 8 Flutter Web starter"
git push origin laurente
```

If your current branch is not `laurente`, replace `laurente` in the final command with your actual branch name. Confirm the commit appears on GitHub before taking the screenshot. Do not claim a push succeeded unless the terminal confirms it.

## 7. Required evidence to capture yourself

1. Terminal showing the successful `flutter run -d chrome` command and the app open in Chrome.
2. VS Code showing the project tree and the `lib` files.
3. Terminal showing a successful Git push, alongside the GitHub repository page with the new commit.

Use real screenshots from your own computer. Do not use sample or generated images as proof of execution.
