# Git, Github and workflow

### Virtual Environment Setup:

1. **Include** **`venv`** **Directory in** **`.gitignore`**:
    *   In your project's `.gitignore` file, make sure to include the `venv` directory to prevent it from being version controlled.
2. **Document Environment Setup**:
    *   Document the setup process for developers. Include instructions on creating a virtual environment using `venv` and installing dependencies using `pip` from the `requirements/dev.txt` file.

### Managing Dependencies:

1. **requirements/dev.txt File**:
    *   Maintain a `requirements/dev.txt` file in your project's root directory, listing all the dependencies required for your project.
    *   Developers should update this file whenever they install or upgrade dependencies using `pip`.
2. **Freeze Dependencies**:
    *   Freeze the current dependencies of your virtual environment into `requirements/dev.txt`:

```plain
  pip freeze > requirements/dev.txt
```

  

### Day-to-Day Development:

1. **Start Your Work**:
*   Switch to the `dev` branch:

```ebnf
git checkout dev
```

*   Make sure your local `dev` is up to date with `upstream`:

```ebnf
git pull upstream dev
```

**2\. Create a Feature Branch**:

*   Create a new branch for your feature:

```maxima
git checkout -b feature/<feature-name>
```

**3\. Work on Your Feature**:

*   Make your changes, commit them locally:

```pgsql
git add .
git commit -m "Your commit message"
```

  

**4\. Push Your Feature Branch**:

*   Push your feature branch to your fork (`origin`):

```maxima
git push origin feature/<feature-name>
```

**5\. Create Pull Request**:

*   Go to your GitHub repository and create a pull request from your feature branch to the `dev` branch of the original repository (`upstream`).

**6\. Review and Merge**:

*   Collaborators review your code, and if everything looks good, they merge your changes into `dev`.

**7\. Update Your Local** **`dev`**:

 *   Fetch the latest changes from `upstream`:

```ebnf
git fetch upstream
```

*   merge changes into your local `dev` branch:

```cos
git merge upstream/dev
```

**8\.** Repeat steps 2-7 for each new feature or bug fix.

### Release Process:

1. **Merge to** **`main`**:
    *   When `dev` is in a stable state and ready for release, create a pull request from `dev` to `main`.
    *   After review, merge `dev` into `main`.
2. **Tagging Releases**:
    *   Tag the release commit on `main` with a version number.
3. **Deployment**:
    *   Deploy the tagged commit on `main` to your production environment.

This workflow ensures that development can happen concurrently on multiple features, with changes being integrated and tested in the `dev` branch before being merged into `main` for release.

  

### Collaboration:

1. **Readme or Contribution Guidelines**:
    *   Review the README or contribution guidelines for detailed instructions on project setup and development workflow.
    *   Collaborate using feature branches and pull requests for code review and merging changes into dev and main branches.
2. **Continuous Integration (CI)**:
    *   Implement a CI/CD pipeline that automatically builds and tests your project using tools like Jenkins, Travis CI, or GitHub Actions.
    *   Include steps in your CI pipeline to create a virtual environment, install dependencies from `requirements/dev.txt`, and run tests.

  

### Collaboration

*   Review the README or contribution guidelines for detailed instructions on project setup and development workflow.
*   Collaborate using feature branches and pull requests for code review and merging changes into `dev` and `main` branches.