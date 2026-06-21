# Git Remote Workflow

This workspace uses one Git remote named `origin` with separate URLs for fetch and push.

- Fetch and pull from the upstream project:
  `https://github.com/pingdotgg/t3code.git`
- Push to the personal repository:
  `https://github.com/Mayuchao-learn/t3code.git`
- Keep `main` tracking `origin/main`, so `git pull` follows the upstream `main` branch.

## Apply to a Fresh Clone

After cloning the upstream repository, set only the push URL:

```bash
git clone https://github.com/pingdotgg/t3code.git
cd t3code
git remote set-url --push origin https://github.com/Mayuchao-learn/t3code.git
```

Verify the result:

```bash
git remote -v
git branch -vv
```

Expected remote output:

```text
origin  https://github.com/pingdotgg/t3code.git (fetch)
origin  https://github.com/Mayuchao-learn/t3code.git (push)
```

With this setup:

```bash
git pull
```

pulls from `https://github.com/pingdotgg/t3code.git`, and:

```bash
git push
```

pushes to `https://github.com/Mayuchao-learn/t3code.git`.

## If the Clone Started from the Personal Repository

If a future checkout was cloned from the personal repository instead:

```bash
git clone https://github.com/Mayuchao-learn/t3code.git
cd t3code
```

Git will set both fetch and push URLs to the personal repository by default. In that state,
`git pull` reads from `https://github.com/Mayuchao-learn/t3code.git`, not from the upstream
project.

Reset the remote URLs before pulling new upstream changes:

```bash
git remote set-url origin https://github.com/pingdotgg/t3code.git
git remote set-url --push origin https://github.com/Mayuchao-learn/t3code.git
git branch --set-upstream-to=origin/main main
```

Then verify with:

```bash
git remote -v
git branch -vv
```

The expected final remote configuration is:

```text
origin  https://github.com/pingdotgg/t3code.git (fetch)
origin  https://github.com/Mayuchao-learn/t3code.git (push)
```
