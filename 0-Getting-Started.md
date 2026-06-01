# Getting Started

Welcome to Lakota Robotics Java training. **No prior coding experience is required.**

## Step 0 — Git and GitHub (do this first)

Before any Java assignment, complete **[0.1 — Git and GitHub](0.1-Git-and-GitHub)** using the Classroom template:

**<https://github.com/LakotaRoboticsTraining/github-starter-course>**

You will learn clone, commit, push, and pull requests — skills used in every assignment.

---

## Step 1 — Install your development environment

### Using a Lakota Controls laptop

If you are on **one of our team laptops**, you can skip installation — **WPILib, VS Code, Java, and Git are already set up** for you. Open the WPILib VS Code shortcut on the desktop (or search for **VS Code** / **FRC** in the start menu) and continue to Step 2.

### Using your own computer

Install the **WPILib VS Code** package. This is the same IDE we use for FRC robot programming. It includes VS Code, the Java tools you need, and Gradle — you do **not** need to install JDK or extensions separately.

Follow the official guide for your operating system:

**[WPILib Installation Guide](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html)**

Summary:

1. Open the guide above and download the **WPILib installer** for your OS (Windows, macOS, or Linux).
2. Run the installer and follow the prompts — it will install **VS Code for FRC**, Java, Gradle, and WPILib tools together.
3. When finished, launch VS Code from the **WPILib / FRC** desktop shortcut or start menu entry the installer created.

Also install **Git** if you do not have it yet: [git-scm.com](https://git-scm.com/)

Verify Java from a terminal inside VS Code (**Terminal → New Terminal**):

```bash
java -version
```

You should see a version number print without an error.

---

## Step 2 — Java assignments (01–12)

Each Java assignment is a GitHub repository from Classroom:

1. Accept the assignment invite link
2. Clone your repo
3. Open the folder in **WPILib VS Code** (File → Open Folder)
4. Read `README.md` and the linked wiki lesson
5. Edit code in `src/main/java/training/dogpark/`
6. Run `./gradlew test` in the integrated terminal until tests pass
7. Commit and push
8. Check the **Actions** tab on GitHub for autograding results

---

## How to read a failing test

JUnit prints the test name and expected vs actual values. Fix one failure at a time and re-run `./gradlew test`.

---

## Team rule: explicit constructors

> **Always write your own constructor.** This starts in [Assignment 01 — 1.0](1.0-‐-Primitives-Main-and-Constructors).

---

## Next step

1. Finish [0.1 Git and GitHub](0.1-Git-and-GitHub)
2. Install WPILib VS Code (or use a team laptop)
3. Start [1.0 — Primitives, Main, and Constructors](1.0-‐-Primitives-Main-and-Constructors) (Assignment 01)

See [Home](Home) for the full curriculum map.
