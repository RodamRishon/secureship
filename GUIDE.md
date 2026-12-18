# SecureShip: step-by-step build guide

Dec 18, 2026 · @R.G. Rishon

## 1. What you are building, in plain words

SecureShip is a robot that checks a deliberately broken web shop every time you save code to GitHub, then locks its findings with a digital signature so nobody can quietly edit them. The broken shop is OWASP Juice Shop, a free practice app that is full of planted mistakes.

The skill behind it is called DevSecOps. In plain words: instead of testing for security once at the end, you add security checks to the automatic line that builds and ships the software. Companies hire for this, which is why it helps your internship chances.

*Diagram: Every push is checked and signed; the app is tested behind a firewall (SecureShip architecture · two parts, 12 boxes)*

**Part 1, the checking line.** Five checks run one after another, each looking for a different kind of problem:

- **Secrets scan (Gitleaks):** looks for passwords or keys accidentally left inside the code.
- **Code scan (Semgrep):** reads the code like a spell-checker and flags risky lines. You will also write one rule of your own.
- **Library scan (Trivy):** compares every add-on the app uses against a public list of versions known to be broken.
- **Image scan (Trivy):** the same list check, but on the packed-up app, the Docker image.
- **Live scan (OWASP ZAP):** starts the app and looks at it from outside, the way a visitor would. This mode only watches and reports; it does not hammer the site.

Then a small script counts the problems, fails the run if there are more than your limit, fingerprints every result file with SHA-256, and signs the fingerprint list with your RSA private key.

**Part 2, the hardened copy.** The same shop is started again, but a visitor now has to pass an HTTPS door (nginx) and then a firewall (ModSecurity with the OWASP rule set) before reaching it. Two small scripts prove it works: one reads the door’s certificate and lock settings, the other sends harmful-looking requests straight to the shop and through the firewall, and checks that only the firewall refuses them.

**Words used in this guide**

- **Pipeline:** the list of automatic steps GitHub runs every time you upload code.
- **Finding:** one problem a scan reports.
- **Docker image:** the app packed with everything it needs. A container is a running copy of an image.
- **Report only vs enforce:** report only prints the counts; enforce makes the run fail when a count is over its limit.

Be honest about the limits when you present it. Juice Shop is built to be insecure, so the counts will be large. A scan finds signs of problems, not proof, and the live scan used here is the gentle kind.

## 2. One-time setup on your MacBook and GitHub

You need a GitHub account, four free programs, and one pair of keys. Do this once; everything later reuses it.

**Step 1. Make the empty repository.** On github.com click New repository. Name it `secureship`. Choose Public (recruiters can then open it, and GitHub runs the checks for free on public repositories). Tick “Add a README”. Click Create.

**Step 2. Install the programs.** Open the Terminal app and run:

```bash
brew install git python
```

Then download and install Docker Desktop from docker.com (choose the Apple silicon version for your M4). Docker is a program that runs other programs in sealed boxes, so you can start a vulnerable web shop without installing anything messy on your Mac. Open Docker Desktop once and leave it running.

Check that everything is there:

```bash
git --version
python3 --version
docker --version
openssl version
```

Each line should print a version number. `openssl` is already on your Mac.

**Step 3. Copy the repository to your Mac.** Replace YOUR-NAME with your GitHub username:

```bash
git clone https://github.com/YOUR-NAME/secureship.git
cd secureship
```

- `git clone` downloads the repository into a new folder called `secureship`.
- `cd secureship` moves Terminal into that folder. Every command in this guide is run from inside it.

**Step 4. Make your signing keys.** This is the first syllabus feature (Module 5, RSA digital signature). The pipeline will sign its result files so nobody can quietly change them later.

```bash
mkdir keys
openssl genrsa -out private.pem 3072
openssl rsa -in private.pem -pubout -out keys/public.pem
echo "private.pem" >> .gitignore
```

Line by line:

1. `mkdir keys` makes a folder called `keys`.
2. `openssl genrsa -out private.pem 3072` creates the private key, a long secret number pair. 3072 is its size in bits; bigger is harder to break. Only you and the pipeline may ever see this file.
3. `openssl rsa -in private.pem -pubout -out keys/public.pem` works out the public key from the private one. The public key can be shared with everyone. It can check a signature but cannot make one.
4. `echo "private.pem" >> .gitignore` tells Git to never upload `private.pem`. This protects you from pushing your secret by accident.

**Step 5. Give the private key to GitHub as a secret.**

1. In Terminal run `cat private.pem | pbcopy`. This copies the whole file to your clipboard.
2. On GitHub open your repository, then Settings, then Secrets and variables, then Actions, then New repository secret.
3. Name: `SIGN_KEY`. Value: paste. The first line must read `-----BEGIN PRIVATE KEY-----` or similar. Click Add secret.
4. Move `private.pem` out of the project folder (for example to your Documents folder) or store it in a password manager. GitHub never shows a secret again after you save it, so keep one safe copy.

**Step 6. Check that Juice Shop runs on your Mac.**

```bash
docker run --rm -p 3000:3000 bkimminich/juice-shop
```

Wait until the text stops scrolling, then open http://localhost:3000 in your browser. You should see a shop selling juice. Press Ctrl+C in Terminal to stop it. If Docker prints a warning about the platform, add `--platform linux/amd64` after `docker run`.

The shop is full of deliberate mistakes. Never put it on the public internet; run it only on your own machine or inside the pipeline.

## 3. Folder layout and the small starter files

Inside your `secureship` folder, make the empty folders first, then tell Git to ignore the generated ones:

```bash
mkdir -p .github/workflows scripts rules waf
printf 'reports/\nwaf/certs/\n' >> .gitignore
```

- `mkdir -p` makes every folder in the list, and does nothing if one already exists.
- The second line adds two more entries to `.gitignore`: `reports/` (results the pipeline makes) and `waf/certs/` (a throwaway certificate). Together with `private.pem` from section 2, nothing generated or secret gets uploaded.

When you finish all sections the project looks like this:

```text
secureship/
  .github/workflows/pipeline.yml     the pipeline (section 4)
  scripts/
    apply_fixes.sh                   fixes applied before the second run (this section)
    make_report.py                   counts the findings (section 5)
    gate.py                          fails the run if over a limit (section 5)
    check_tls.py                     reads the HTTPS certificate (section 5)
    attack_test.sh                   firewall test (section 5)
  rules/weak-hash.yml                your own code-scan rule (this section)
  waf/
    docker-compose.yml               shop + firewall + HTTPS door (section 6)
    nginx.conf                       settings for the HTTPS door (section 6)
  keys/public.pem                    the public half of your signing key
  .gitignore
  README.md
```

Create each file with any editor. On your Mac, `code .` opens the folder in Visual Studio Code if you have it; otherwise `nano rules/weak-hash.yml` works in Terminal (Ctrl+O then Enter saves, Ctrl+X exits).

### File 1: `rules/weak-hash.yml`, your own code-scan rule

This teaches the code scan one extra thing to look for: old, broken hash functions. It is the Module 4 topic (MD5 and SHA) turned into a real check.

```yaml
rules:
  - id: weak-hash-md5-sha1
    languages: [javascript, typescript]
    severity: ERROR
    message: MD5 and SHA-1 are broken for security use. Use SHA-256 or stronger, and a slow password hash such as bcrypt or argon2 for passwords.
    pattern-either:
      - pattern: $X.createHash("md5")
      - pattern: $X.createHash("sha1")
```

Line by line:

1. `rules:` starts the list of rules in this file.
2. `- id: weak-hash-md5-sha1` gives the rule a name. The report will show this name, and a later script counts findings by it.
3. `languages: [javascript, typescript]` says which code files to read. Juice Shop is written in TypeScript.
4. `severity: ERROR` marks a match as serious. The limits check later counts ERRORs.
5. `message:` is the sentence shown next to each match.
6. `pattern-either:` means a line matches if it fits any one of the patterns below.
7. `$X.createHash("md5")` matches any code that asks for an MD5 hash. `$X` stands for any name, so `crypto.createHash` and `nodeCrypto.createHash` both match. The quote style does not matter.
8. The last pattern is the same for SHA-1.

Why these two are flagged: both can be attacked by finding two different inputs with the same fingerprint (a collision). That is the idea behind the birthday attack in your Module 4.

### File 2: `scripts/apply_fixes.sh`, the fix for the second run

The first pipeline run scans Juice Shop as it is (the “before”). The second run applies this script first (the “after”), so you can show the finding count drop.

```bash
#!/usr/bin/env bash
set -e

FILE=app/lib/insecurity.ts

echo "Looking for the weak hash in $FILE"
grep -n "createHash('md5')" "$FILE"

sed -i "s/createHash('md5')/createHash('sha256')/" "$FILE"

echo "After the fix:"
grep -n "createHash(" "$FILE"
```

Line by line:

1. `#!/usr/bin/env bash` tells the computer this file is a Bash script.
2. `set -e` means: stop at the first line that fails. This matters on the next steps.
3. `FILE=app/lib/insecurity.ts` stores the path of the file that holds Juice Shop’s hashing function. The pipeline downloads the shop into a folder called `app`.
4. `echo ...` prints a message so the log is readable.
5. `grep -n "createHash('md5')" "$FILE"` searches the file for the MD5 line and prints it with its line number. If the line is not found, `grep` fails and `set -e` stops the whole script. That is deliberate: if Juice Shop has moved the code, you find out instead of getting a fake fix.
6. `sed -i "s/createHash('md5')/createHash('sha256')/" "$FILE"` replaces MD5 with SHA-256 inside the file. In `s/old/new/`, the text between the first two slashes is replaced by the text between the last two.
7. The last two lines print every `createHash(` line so the log shows the result.

Two things to know and to say out loud in your presentation:

- SHA-256 is far safer than MD5, but one plain fast hash is still not how passwords should be stored. The proper fix is a salted, deliberately slow password hash such as bcrypt or argon2. Your report should say that.
- If `grep` cannot find the line, search the shop’s code yourself with `grep -rn "createHash('md5')" app/lib app/routes` (after the pipeline or a local clone has put the code in `app`) and change the `FILE=` path. Also run the fixed shop once and log in with a test account, to confirm the change did not break login.

This script uses Linux `sed`, which is what the pipeline runs on. If you ever run it on your Mac, change `sed -i` to `sed -i ''`.

## 4. The pipeline file, explained line by line

This is the main file. Create it at `.github/workflows/pipeline.yml`. Paste the whole thing first, then read the explanations under it. GitHub reads every file in that folder and runs it automatically.

```yaml
name: SecureShip pipeline

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      apply_fixes:
        description: Apply our fixes before scanning
        type: boolean
        default: false

env:
  JUICE_REPO: juice-shop/juice-shop
  JUICE_REF: master

permissions:
  contents: read

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - name: Get our own repository
        uses: actions/checkout@v4

      - name: Get the shop code we will test
        uses: actions/checkout@v4
        with:
          repository: ${{ env.JUICE_REPO }}
          ref: ${{ env.JUICE_REF }}
          path: app

      - name: Drop the shop's Git history, we only scan files
        run: rm -rf app/.git

      - name: Apply our fixes (only when asked)
        if: ${{ inputs.apply_fixes }}
        run: bash scripts/apply_fixes.sh

      - name: Install Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Make a folder for results
        run: mkdir -p reports && chmod 777 reports

      - name: Scan 1, secrets (Gitleaks)
        run: |
          docker run --rm -v "$PWD:/work" zricethezav/gitleaks:v8.18.4 detect --source /work/app --no-git --report-format json --report-path /work/reports/gitleaks.json --exit-code 0

      - name: Scan 2, code (Semgrep)
        run: |
          pip install semgrep
          semgrep scan --config rules/ --config p/javascript --config p/owasp-top-ten --json --output reports/semgrep.json app/

      - name: Scan 3, libraries (Trivy)
        run: |
          docker run --rm -v "$PWD:/work" aquasec/trivy:latest fs --scanners vuln --format json --output /work/reports/trivy-libs.json /work/app

      - name: Build the shop image
        run: docker build -t juice:ci app

      - name: Scan 4, image (Trivy)
        run: |
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:/work" aquasec/trivy:latest image --scanners vuln --format json --output /work/reports/trivy-image.json juice:ci

      - name: Start the shop
        run: |
          docker run -d --name juice -p 3000:3000 juice:ci
          for i in $(seq 1 40); do curl -sf http://localhost:3000 > /dev/null && break; sleep 3; done

      - name: Scan 5, live app (ZAP)
        run: |
          docker run --rm --network host -v "$PWD/reports:/zap/wrk" ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:3000 -J zap.json -r zap.html -I

      - name: Count the findings
        run: python3 scripts/make_report.py

      - name: Fingerprint and sign the results
        env:
          SIGN_KEY: ${{ secrets.SIGN_KEY }}
        run: |
          cd reports
          sha256sum *.json *.md *.html > MANIFEST.txt
          printf '%s\n' "$SIGN_KEY" > /tmp/private.pem
          openssl dgst -sha256 -sign /tmp/private.pem -out MANIFEST.sig MANIFEST.txt
          rm /tmp/private.pem
          openssl dgst -sha256 -verify ../keys/public.pem -signature MANIFEST.sig MANIFEST.txt

      - name: Save the results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: secureship-reports
          path: reports/

      - name: Check the limits
        env:
          MAX_SAST_ERRORS: ${{ vars.MAX_SAST_ERRORS || '999999' }}
          MAX_CRITICAL_LIBS: ${{ vars.MAX_CRITICAL_LIBS || '999999' }}
          MAX_ZAP_HIGH: ${{ vars.MAX_ZAP_HIGH || '999999' }}
          MAX_WEAK_HASH: ${{ vars.MAX_WEAK_HASH || '999999' }}
        run: python3 scripts/gate.py

  harden:
    runs-on: ubuntu-latest
    needs: scan
    if: ${{ !cancelled() }}
    steps:
      - name: Get our own repository
        uses: actions/checkout@v4

      - name: Make a throwaway certificate
        run: |
          mkdir -p waf/certs
          openssl req -x509 -newkey rsa:2048 -nodes -keyout waf/certs/server.key -out waf/certs/server.crt -days 2 -subj "/CN=localhost"

      - name: Start shop, firewall and HTTPS door
        run: docker compose -f waf/docker-compose.yml up -d

      - name: Wait until the door answers
        run: |
          for i in $(seq 1 60); do curl -skf https://localhost:8443/ > /dev/null && exit 0; sleep 3; done
          docker compose -f waf/docker-compose.yml logs
          exit 1

      - name: Firewall test
        run: bash scripts/attack_test.sh

      - name: HTTPS check
        run: |
          pip install cryptography
          python3 scripts/check_tls.py localhost 8443

      - name: Save the HTTPS report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: tls-report
          path: reports/
```

### Part A. The top of the file (before any steps)

1. `name: SecureShip pipeline` is the title shown in the Actions tab on GitHub.
2. `on:` says when the pipeline runs. Two triggers follow.
3. `push: branches: [main]` runs it every time you upload code to the `main` branch.
4. `workflow_dispatch:` adds a Run workflow button on GitHub so you can start it by hand.
5. `inputs: apply_fixes:` adds a tick box on that button. `type: boolean` means yes or no, and `default: false` means unticked. Ticking it runs the “after” version with your fixes.
6. `env:` sets values the whole file can reuse. `JUICE_REPO` is the shop’s address on GitHub. `JUICE_REF: master` is which version to download. Later you can change `master` to a release number so every run tests exactly the same code.
7. `permissions: contents: read` means the pipeline may only read your repository, not change it. Give a robot the least power it needs.
8. `jobs:` starts the list of jobs. A job is a group of steps that share one fresh computer. There are two: `scan` and `harden`.
9. `runs-on: ubuntu-latest` asks GitHub for a clean Linux computer that is thrown away afterwards.

### Part B. Getting ready (the first six steps of `scan`)

1. `uses: actions/checkout@v4` is a ready-made step that downloads your own repository onto that computer, so it can see your scripts.
2. The second `checkout` downloads Juice Shop. `repository:` and `ref:` use the two values from `env:` (`${{ env.NAME }}` means “insert the value of NAME here”). `path: app` puts it in a folder called `app`.
3. `rm -rf app/.git` deletes the shop’s hidden Git history folder. The scanners then read only the real files, which is faster and avoids noise.
4. `if: ${{ inputs.apply_fixes }}` makes the next step run only when the tick box was ticked. It runs your fix script from section 3.
5. `actions/setup-python@v5` installs Python 3.12 so the `pip` and `python3` commands behave predictably.
6. `mkdir -p reports && chmod 777 reports` makes the results folder and lets any program write to it. The ZAP scanner runs as a different user inside its box and would otherwise be refused. This is safe because the computer is thrown away after the run.

### Part C. The five scans

**Scan 1, secrets (Gitleaks)**

```bash
docker run --rm -v "$PWD:/work" zricethezav/gitleaks:v8.18.4 detect --source /work/app --no-git --report-format json --report-path /work/reports/gitleaks.json --exit-code 0
```

1. `docker run` starts a program inside a sealed box. `--rm` deletes the box when it finishes.
2. `-v "$PWD:/work"` shares the current folder into the box under the name `/work`. `$PWD` means “the folder I am in”.
3. `zricethezav/gitleaks:v8.18.4` is the program and its exact version. Pinning the version means it behaves the same every time.
4. `detect` tells Gitleaks to hunt for secrets such as passwords and keys.
5. `--source /work/app` is where to look. `--no-git` means “treat these as plain files, not as a Git history”.
6. `--report-format json --report-path ...` saves the answer as a JSON file (a simple structured text file) in the results folder.
7. `--exit-code 0` means “do not fail the run just because you found secrets”. Juice Shop has fake ones planted on purpose, and we only want to count them.

**Scan 2, code (Semgrep)**

```bash
pip install semgrep
semgrep scan --config rules/ --config p/javascript --config p/owasp-top-ten --json --output reports/semgrep.json app/
```

1. `pip install semgrep` downloads the tool.
2. `semgrep scan` reads code files and looks for risky patterns.
3. `--config rules/` loads your own rule from section 3.
4. `--config p/javascript` and `--config p/owasp-top-ten` load two public rule collections from Semgrep’s website. The second one is the OWASP list of the most common web mistakes (Module 7 web security).
5. `--json --output reports/semgrep.json` saves the findings to a file.
6. `app/` is the folder to read.

**Scan 3, libraries (Trivy)**

```bash
docker run --rm -v "$PWD:/work" aquasec/trivy:latest fs --scanners vuln --format json --output /work/reports/trivy-libs.json /work/app
```

1. Same `docker run` pattern as before, now with the Trivy program.
2. `fs` means “scan a folder of files”. Trivy finds the app’s list of add-ons (`package-lock.json`) and checks each version against a public list of known flaws.
3. `--scanners vuln` means “only check for known flaws”.
4. `--format json --output ...` saves the answer. The last path, `/work/app`, is the folder to scan.
5. If Trivy ever says it was rate limited while downloading its list, press Re-run jobs on GitHub. It is a temporary limit on their side.

**Build the image, then Scan 4 (Trivy on the packed app)**

```bash
docker build -t juice:ci app
```

- `docker build` packs the shop into an image using the recipe file (`Dockerfile`) that comes with it. `-t juice:ci` gives the image a name. `app` is the folder holding the recipe. This takes a few minutes.

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:/work" aquasec/trivy:latest image --scanners vuln --format json --output /work/reports/trivy-image.json juice:ci
```

- `-v /var/run/docker.sock:/var/run/docker.sock` lets the Trivy box see the images on the computer. Without it Trivy could not find `juice:ci`.
- `image ... juice:ci` means “scan this packed image” instead of a folder. The rest is the same as Scan 3.

**Start the shop, then Scan 5 (ZAP on the running app)**

```bash
docker run -d --name juice -p 3000:3000 juice:ci
for i in $(seq 1 40); do curl -sf http://localhost:3000 > /dev/null && break; sleep 3; done
```

1. `-d` runs the shop in the background. `--name juice` names it. `-p 3000:3000` makes the shop reachable at `localhost:3000`.
2. The `for` line is a waiting loop. It tries up to 40 times to open the shop page and waits 3 seconds between tries. `curl -sf` fetches the page quietly and reports failure if it cannot. `> /dev/null` hides the page text. `&& break` leaves the loop as soon as the shop answers.

```bash
docker run --rm --network host -v "$PWD/reports:/zap/wrk" ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:3000 -J zap.json -r zap.html -I
```

1. `--network host` lets the ZAP box use the computer’s own network, so `localhost:3000` really is the shop.
2. `-v "$PWD/reports:/zap/wrk"` is the folder where ZAP saves its files. ZAP always writes to `/zap/wrk`.
3. `zap-baseline.py` is ZAP’s gentle mode. It opens the site, follows its links, and watches the replies for problems. It does not try to break in. Say this honestly in your presentation.
4. `-t` is the target address. `-J zap.json` and `-r zap.html` name the two report files (one for scripts, one for people).
5. `-I` means “do not fail the step just because there are warnings”.

### Part D. Count, sign, save, check limits

**Count the findings**

`python3 scripts/make_report.py` runs your counting script from section 5. It reads the five result files and writes `summary.json` (for scripts) and `summary.md` (for people).

**Fingerprint and sign the results** (syllabus: Modules 4 and 5)

```bash
cd reports
sha256sum *.json *.md *.html > MANIFEST.txt
printf '%s\n' "$SIGN_KEY" > /tmp/private.pem
openssl dgst -sha256 -sign /tmp/private.pem -out MANIFEST.sig MANIFEST.txt
rm /tmp/private.pem
openssl dgst -sha256 -verify ../keys/public.pem -signature MANIFEST.sig MANIFEST.txt
```

1. `env: SIGN_KEY: ${{ secrets.SIGN_KEY }}` hands the secret from section 2 to this step as a variable named `SIGN_KEY`. GitHub hides its value in the logs.
2. `cd reports` moves into the results folder.
3. `sha256sum *.json *.md *.html > MANIFEST.txt` computes the SHA-256 fingerprint of every result file and writes the list into `MANIFEST.txt`. Change one letter in any file and its fingerprint changes completely. That is the hash idea from Module 4.
4. `printf '%s\n' "$SIGN_KEY" > /tmp/private.pem` writes your private key into a temporary file, because the signing command needs a file.
5. `openssl dgst -sha256 -sign ... -out MANIFEST.sig MANIFEST.txt` fingerprints `MANIFEST.txt` again and locks that fingerprint with your private key. The output, `MANIFEST.sig`, is an RSA digital signature (Module 5).
6. `rm /tmp/private.pem` deletes the temporary key straight away.
7. `openssl dgst -sha256 -verify ../keys/public.pem -signature MANIFEST.sig MANIFEST.txt` checks the signature with the public key. It prints `Verified OK`. If anyone changed the list, it would print a failure and stop the pipeline.

What this gives you: anyone can download the results later, run the same verify command with your public key, and know that the results are exactly what the pipeline produced.

**Save the results**

- `if: always()` means “run this step even if an earlier step failed”, so you can still download the reports of a failed run.
- `actions/upload-artifact@v4` attaches the `reports/` folder to the run page under the name `secureship-reports`.

**Check the limits**

- `env:` lists four limits. `${{ vars.MAX_SAST_ERRORS || '999999' }}` means “use the repository variable of that name; if you have not set one, use 999999”. So at first nothing can fail. Section 7 shows how to lower the limits.
- `python3 scripts/gate.py` compares the counts with the limits and fails the run if any count is too high.

### Part E. The second job, `harden`

1. `needs: scan` makes it wait until the first job has finished.
2. `if: ${{ !cancelled() }}` makes it run even if the limits check failed, so you still get the firewall and HTTPS results.
3. The certificate step runs `openssl req -x509 -newkey rsa:2048 -nodes -keyout waf/certs/server.key -out waf/certs/server.crt -days 2 -subj "/CN=localhost"`. In plain words: make a new 2048-bit RSA key and a certificate for it that vouches for itself (`-x509`, `-newkey rsa:2048`). `-nodes` leaves the key without a password so nginx can read it. `-days 2` makes it valid for two days. `-subj "/CN=localhost"` sets the name written on it. This is the X.509 certificate from Module 5.
4. `docker compose -f waf/docker-compose.yml up -d` starts all three boxes (shop, firewall, HTTPS door) from the file in section 6.
5. The waiting loop tries `https://localhost:8443/` up to 60 times. `-k` tells curl to accept our self-made certificate, and `exit 0` leaves the step as soon as it works. If it never works, the logs are printed and the step fails with `exit 1`.
6. `bash scripts/attack_test.sh` runs the firewall test from section 5.
7. `pip install cryptography` and `python3 scripts/check_tls.py localhost 8443` read the door’s certificate and lock settings (section 5).
8. The last step saves `reports/` (which holds `tls.json`) as a download named `tls-report`.

After you paste the file, do not push yet. The pipeline needs the helper scripts from the next sections first.

## 5. The helper scripts, line by line

Four small files in the `scripts` folder. The pipeline calls them by name.

### Script 1: `scripts/make_report.py`, counts the findings

Each scanner writes a different style of result file. This script reads them all and boils them down to a few numbers.

```python
import collections
import json
import pathlib

REPORTS = pathlib.Path("reports")


def load(name):
    path = REPORTS / name
    if not path.exists():
        return None
    text = path.read_text().strip()
    if not text:
        return None
    return json.loads(text)


def count_secrets():
    data = load("gitleaks.json") or []
    return len(data)


def count_semgrep():
    data = load("semgrep.json") or {"results": []}
    levels = collections.Counter(r["extra"]["severity"] for r in data["results"])
    weak_hash = sum(1 for r in data["results"] if "weak-hash" in r["check_id"])
    return {"ERROR": levels["ERROR"], "WARNING": levels["WARNING"], "INFO": levels["INFO"]}, weak_hash


def count_trivy(name):
    data = load(name) or {}
    levels = collections.Counter()
    for result in data.get("Results") or []:
        for vuln in result.get("Vulnerabilities") or []:
            levels[vuln["Severity"]] += 1
    return {level: levels[level] for level in ["CRITICAL", "HIGH", "MEDIUM", "LOW"]}


def count_zap():
    data = load("zap.json") or {}
    names = {"3": "High", "2": "Medium", "1": "Low", "0": "Info"}
    levels = collections.Counter()
    for site in data.get("site") or []:
        for alert in site.get("alerts") or []:
            levels[names[str(alert["riskcode"])]] += 1
    return {name: levels[name] for name in ["High", "Medium", "Low", "Info"]}


semgrep, weak_hash = count_semgrep()
summary = {
    "secrets": count_secrets(),
    "semgrep": semgrep,
    "weak_hash_findings": weak_hash,
    "trivy_libs": count_trivy("trivy-libs.json"),
    "trivy_image": count_trivy("trivy-image.json"),
    "zap": count_zap(),
}

(REPORTS / "summary.json").write_text(json.dumps(summary, indent=2))

libs = summary["trivy_libs"]
image = summary["trivy_image"]
zap = summary["zap"]

lines = [
    "# SecureShip summary",
    "",
    "| Check | Result |",
    "| --- | --- |",
    f"| Secrets found | {summary['secrets']} |",
    f"| Code scan: ERROR / WARNING / INFO | {semgrep['ERROR']} / {semgrep['WARNING']} / {semgrep['INFO']} |",
    f"| Weak hash uses (MD5, SHA-1) | {weak_hash} |",
    f"| Library flaws: CRITICAL / HIGH | {libs['CRITICAL']} / {libs['HIGH']} |",
    f"| Image flaws: CRITICAL / HIGH | {image['CRITICAL']} / {image['HIGH']} |",
    f"| Live scan: High / Medium / Low | {zap['High']} / {zap['Medium']} / {zap['Low']} |",
]

(REPORTS / "summary.md").write_text("\n".join(lines) + "\n")
print("\n".join(lines))
```

Line by line:

1. The three `import` lines load tools Python already has: `collections` for counting, `json` for reading result files, `pathlib` for file paths.
2. `REPORTS = pathlib.Path("reports")` stores the results folder’s path under a short name.
3. `def load(name):` defines a helper that opens one result file. It returns nothing if the file is missing or empty, so one failed scan does not crash everything. Otherwise `json.loads` turns the text into Python lists and dictionaries.
4. `count_secrets` loads the Gitleaks file. It is a list with one entry per secret found, so `len(data)` is the count. `or []` means “if there is nothing, use an empty list”.
5. `count_semgrep` loads the Semgrep file and counts the findings by level (ERROR, WARNING, INFO) with a `Counter`, which is a tally sheet. The `weak_hash` line counts only findings whose rule name contains `weak-hash`, which is your own rule from section 3.
6. `count_trivy` walks through every entry in `Results`, then every flaw in it, and tallies them by severity. The `or []` parts protect against entries that have no flaws. It is used twice, once for libraries and once for the image.
7. `count_zap` does the same for ZAP. ZAP labels danger with a number as text: 3 is High, 2 Medium, 1 Low, 0 Info. The `names` dictionary translates the number to a word.
8. The block that starts `semgrep, weak_hash = ...` calls all five counters and collects the answers in one dictionary called `summary`.
9. `write_text(json.dumps(summary, indent=2))` saves it as `summary.json`, laid out with indents so a person can read it.
10. The `lines = [...]` list builds a small table in Markdown. Each line starting with `f"` is a text with values slotted in where you see `{...}`.
11. The last two lines save the table as `summary.md` and also print it, so it appears in the pipeline log.

### Script 2: `scripts/gate.py`, fails the run if there are too many problems

```python
import json
import os
import sys

summary = json.load(open("reports/summary.json"))

checks = [
    ("Code scan, ERROR level", summary["semgrep"]["ERROR"], int(os.environ["MAX_SAST_ERRORS"])),
    ("Weak hash uses", summary["weak_hash_findings"], int(os.environ["MAX_WEAK_HASH"])),
    ("Library flaws, CRITICAL", summary["trivy_libs"]["CRITICAL"], int(os.environ["MAX_CRITICAL_LIBS"])),
    ("Live scan, High", summary["zap"]["High"], int(os.environ["MAX_ZAP_HIGH"])),
]

failed = False
for name, found, allowed in checks:
    ok = found <= allowed
    print(("OK   " if ok else "FAIL ") + f"{name}: found {found}, allowed {allowed}")
    if not ok:
        failed = True

sys.exit(1 if failed else 0)
```

1. `summary = json.load(open(...))` reads the numbers `make_report.py` saved.
2. `checks` is a list of four rows. Each row has a label, the number found, and the number allowed. The allowed numbers come from the environment variables set in the pipeline file (`os.environ["..."]`), and `int(...)` turns the text into a number.
3. `failed = False` starts as “nothing wrong yet”.
4. The `for` loop goes through each row. `ok = found <= allowed` is true when the count is within the limit.
5. The `print` line shows `OK` or `FAIL` plus the numbers, so the log reads like a checklist.
6. If any row fails, `failed` becomes true.
7. `sys.exit(1 if failed else 0)` ends the program with a code. 0 means success. Any other code makes the GitHub step, and so the pipeline, fail. This is the “gate”.

### Script 3: `scripts/check_tls.py`, reads the HTTPS door (Modules 3, 5 and 6)

```python
import datetime
import json
import os
import socket
import ssl
import sys

from cryptography import x509
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec, rsa

host = sys.argv[1]
port = int(sys.argv[2])

context = ssl.create_default_context()
context.check_hostname = False
context.verify_mode = ssl.CERT_NONE

with socket.create_connection((host, port), timeout=10) as raw:
    with context.wrap_socket(raw, server_hostname=host) as tls:
        version = tls.version()
        cipher_name, _, cipher_bits = tls.cipher()
        der = tls.getpeercert(binary_form=True)

cert = x509.load_der_x509_certificate(der)
public_key = cert.public_key()

if isinstance(public_key, rsa.RSAPublicKey):
    key_type = "RSA"
    key_bits = public_key.key_size
elif isinstance(public_key, ec.EllipticCurvePublicKey):
    key_type = "Elliptic curve"
    key_bits = public_key.key_size
else:
    key_type = "Other"
    key_bits = 0

if version == "TLSv1.3":
    key_exchange = "ephemeral Diffie-Hellman (built into TLS 1.3)"
elif "ECDHE" in cipher_name:
    key_exchange = "ECDHE (Diffie-Hellman on elliptic curves)"
elif "DHE" in cipher_name:
    key_exchange = "DHE (Diffie-Hellman)"
else:
    key_exchange = "no Diffie-Hellman, so no forward secrecy"

expires = cert.not_valid_after_utc
self_signed = cert.issuer == cert.subject
fingerprint = cert.fingerprint(hashes.SHA256()).hex()

problems = []
if version not in ("TLSv1.2", "TLSv1.3"):
    problems.append("TLS version is old: " + str(version))
if key_type == "RSA" and key_bits < 2048:
    problems.append("RSA key is shorter than 2048 bits")
if expires < datetime.datetime.now(datetime.timezone.utc):
    problems.append("certificate has expired")

result = {
    "tls_version": version,
    "cipher": cipher_name,
    "cipher_bits": cipher_bits,
    "key_exchange": key_exchange,
    "certificate_key": f"{key_type} {key_bits} bits",
    "issuer": cert.issuer.rfc4514_string(),
    "self_signed": self_signed,
    "expires": expires.isoformat(),
    "sha256_fingerprint": fingerprint,
    "problems": problems,
}

os.makedirs("reports", exist_ok=True)
with open("reports/tls.json", "w") as f:
    json.dump(result, f, indent=2)

print(json.dumps(result, indent=2))
if self_signed:
    print("Note: self-signed certificate. Fine for this test. A real site needs one signed by a trusted authority (PKI).")
sys.exit(1 if problems else 0)
```

Line by line:

1. The `import` lines load Python’s built-in network and time tools, plus the `cryptography` library you install in the pipeline. It reads certificates.
2. `host = sys.argv[1]` and `port = ...` take the two words typed after the script name: `localhost` and `8443`.
3. The three `context` lines prepare a secure connection. We switch off the check that the certificate is trusted (`CERT_NONE`) because ours is home-made. We still want to read it, not judge who signed it.
4. The `with socket.create_connection(...)` block opens a connection to the door, performs the TLS handshake (`wrap_socket`), and reads three things: the TLS version, the cipher suite in use, and the certificate in raw form (`der`).
5. `x509.load_der_x509_certificate(der)` turns the raw bytes into a certificate you can ask questions about. This is the X.509 format from Module 5.
6. The `if isinstance(...)` block finds out whether the certificate’s key is RSA or elliptic curve and how many bits long it is (Modules 3 and 5).
7. The `key_exchange` block reads the cipher’s name to say how the two sides agreed on a secret key. TLS 1.3 always uses a temporary Diffie-Hellman exchange. For TLS 1.2, a name containing `ECDHE` means the elliptic-curve version. This is the key exchange topic from Module 3.
8. `expires`, `self_signed` and `fingerprint` collect three facts: the end date, whether the issuer and the owner are the same (a self-signed certificate vouches for itself), and the SHA-256 fingerprint of the certificate (Module 4).
9. The `problems` list collects real faults: an old TLS version, a short key, or an expired certificate.
10. `result = {...}` gathers everything into one dictionary. The next lines save it as `reports/tls.json` and print it.
11. The last line stops with code 1 if any problem was found, which fails the pipeline step.

### Script 4: `scripts/attack_test.sh`, proves the firewall works

```bash
#!/usr/bin/env bash
DIRECT=http://localhost:3000
FIREWALL=http://localhost:8080

PAYLOADS=(
  '/rest/products/search?q=%3Cscript%3Ealert(1)%3C/script%3E'
  '/rest/products/search?q=%27%20OR%201%3D1--'
)

failed=0
for path in "${PAYLOADS[@]}"; do
  direct=$(curl -s -o /dev/null -w "%{http_code}" "$DIRECT$path")
  through=$(curl -s -o /dev/null -w "%{http_code}" "$FIREWALL$path")
  echo "$path"
  echo "  straight to the shop: $direct"
  echo "  through the firewall: $through"
  if [ "$through" != "403" ] || [ "$direct" = "403" ]; then
    failed=1
  fi
done

if [ "$failed" = "0" ]; then
  echo "PASS: the firewall blocked what the shop alone let through"
else
  echo "FAIL: check the firewall settings"
fi
exit $failed
```

1. `DIRECT` and `FIREWALL` store two addresses: the shop itself (port 3000) and the firewall in front of it (port 8080).
2. `PAYLOADS=( ... )` is a list of two harmful-looking web addresses. The first tries to slip a script into the search box (a cross-site scripting attempt). The second is the classic `' OR 1=1--` trick that tries to fool a database search (an SQL injection attempt). The odd `%3C`-style pieces are how special characters are written inside a web address.
3. `failed=0` starts as “nothing wrong yet”.
4. `for path in ...` repeats the next lines once per address.
5. `curl -s -o /dev/null -w "%{http_code}"` sends the request, hides the page, and prints only the reply number. 200 means “OK, here is the page”, and 403 means “forbidden”. We do this once straight to the shop and once through the firewall.
6. The three `echo` lines print the results so the log is readable.
7. The `if` line marks a failure when the firewall did not answer 403, or when the shop on its own already answered 403 (then the test proves nothing).
8. The last block prints PASS or FAIL, and `exit $failed` gives the pipeline the matching result.

Expected outcome: the shop alone answers 200 (or 500), the firewall answers 403. If both numbers come out the same, the test fails on purpose, because then you have not shown the firewall doing anything.

## 6. The firewall and HTTPS door, line by line

Two files in the `waf` folder start three boxes that sit in a row: the HTTPS door, then the firewall, then the shop. A visitor can only reach the shop by passing through the first two.

### File 1: `waf/docker-compose.yml`

```yaml
services:
  juice:
    image: bkimminich/juice-shop
    ports:
      - "3000:3000"

  waf:
    image: owasp/modsecurity-crs:nginx
    environment:
      BACKEND: http://juice:3000
      PORT: "8080"
    ports:
      - "8080:8080"
    depends_on:
      - juice

  door:
    image: nginx:alpine
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/certs:ro
    ports:
      - "8443:8443"
    depends_on:
      - waf
```

Line by line:

1. `services:` starts the list of boxes to run together. Docker Compose is the tool that starts several boxes from one file.
2. `juice:` is the first box, the shop. `image: bkimminich/juice-shop` is the ready-made shop from Docker Hub. `ports: - "3000:3000"` makes it reachable on your computer at port 3000. We keep this open on purpose, so the attack test can send the same bad request straight to the shop for comparison.
3. `waf:` is the firewall box. `image: owasp/modsecurity-crs:nginx` is a web server with the ModSecurity filter and the OWASP Core Rule Set (a large, maintained list of attack patterns) already installed.
4. `BACKEND: http://juice:3000` tells the firewall where to forward good requests. `juice` is the name of the other box; Compose lets boxes find each other by name. `PORT: "8080"` is the port the firewall listens on.
5. `ports: - "8080:8080"` opens that port to your computer, for the attack test.
6. `depends_on: - juice` starts the shop first.
7. `door:` is the HTTPS door. `image: nginx:alpine` is a small web server.
8. `volumes:` copies two things into the box. Your settings file goes to `/etc/nginx/nginx.conf`, and your certificate folder goes to `/certs`. `:ro` means read-only, so the box cannot change them. The `./` paths are relative to the folder holding this file, which is `waf`.
9. `ports: - "8443:8443"` opens the secure port. Port 8443 is the usual stand-in for 443 (HTTPS) when you cannot use the real one.
10. `depends_on: - waf` starts the firewall before the door.

### File 2: `waf/nginx.conf`

```nginx
events {}

http {
  server {
    listen 8443 ssl;
    ssl_certificate /certs/server.crt;
    ssl_certificate_key /certs/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
      proxy_pass http://waf:8080;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-Proto https;
    }
  }
}
```

Line by line:

1. `events {}` is a required empty section. nginx refuses to start without it.
2. `http {` and `server {` open the settings for one website.
3. `listen 8443 ssl;` listens on port 8443 and speaks encrypted HTTPS (Module 6, TLS).
4. `ssl_certificate` and `ssl_certificate_key` point to the certificate and its private key made by the pipeline (Module 5, X.509). The certificate is what the visitor’s browser checks.
5. `ssl_protocols TLSv1.2 TLSv1.3;` allows only the two safe versions of TLS. Older versions, which have known weaknesses, are refused. Your `check_tls.py` script then confirms it.
6. `location / {` means “for every address on this site”.
7. `proxy_pass http://waf:8080;` hands the request to the firewall box. The door never talks to the shop directly.
8. The two `proxy_set_header` lines pass along the original site name and tell the box behind that the visitor used HTTPS.

### Try it on your Mac before you push anything

This catches mistakes in minutes instead of waiting for GitHub. Run these from the `secureship` folder:

```bash
printf '.venv/\n' >> .gitignore
mkdir -p waf/certs
openssl req -x509 -newkey rsa:2048 -nodes -keyout waf/certs/server.key -out waf/certs/server.crt -days 2 -subj "/CN=localhost"
docker compose -f waf/docker-compose.yml up -d
bash scripts/attack_test.sh
python3 -m venv .venv
source .venv/bin/activate
pip install cryptography
python3 scripts/check_tls.py localhost 8443
docker compose -f waf/docker-compose.yml down
```

1. The first line makes Git ignore a Python helper folder you are about to create.
2. The next two lines make the throwaway certificate, as in the pipeline.
3. `docker compose ... up -d` starts the three boxes in the background. The first time, Docker downloads the images, so wait a minute or two.
4. `attack_test.sh` should end with `PASS`.
5. `python3 -m venv .venv` and `source .venv/bin/activate` make a private Python workspace, because newer Macs refuse to install packages into the main one. `pip install cryptography` installs into that workspace only.
6. `check_tls.py` should print the TLS version, the cipher and the certificate details, with an empty `problems` list.
7. `docker compose ... down` stops and removes the three boxes.

If `attack_test.sh` fails here, fix it here first (see section 10).

## 7. Running it: before, after, and tightening the limits

**Step 1. Upload everything.** From the `secureship` folder:

```bash
git add .
git status
git commit -m "Add SecureShip pipeline"
git push
```

- `git add .` marks every new file for upload.
- `git status` lists what is about to go. Read it. You must **not** see `private.pem`, `reports/`, `waf/certs/` or `.venv/`. If you do, stop and check `.gitignore`.
- `git commit` saves a labelled snapshot. `git push` sends it to GitHub, which starts the pipeline.

**Step 2. Watch it run.** On GitHub open the Actions tab, click SecureShip pipeline, then click the newest run. Each step shows a green tick or a red cross. The first run takes about 10 to 20 minutes because the shop image has to be built. A red cross on a scan step usually means a typo in a command; click the step to read the error (section 10 lists the common ones).

**Step 3. Download the “before” results.** At the bottom of the run page, under Artifacts, download `secureship-reports` and unzip it. Open `summary.md` and write the numbers down or screenshot them. This is your before. The limits step passes on this run because the limits are still huge.

**Step 4. Make the “after” run.**

1. Actions tab, then SecureShip pipeline, then the Run workflow button.
2. Tick Apply our fixes before scanning, then click Run workflow.
3. When it finishes, download the new `secureship-reports` and compare `summary.md` with the first one.

What to expect, honestly: the Weak hash uses count should fall, because the fix replaces MD5. If a few remain, the log of the fix step shows only one file was changed; search for the others with `grep -rn "createHash('md5')" app` and add a `sed` line for each in `apply_fixes.sh`. The library, image and live-scan counts will barely move, because one code fix does not change which libraries the shop uses. That is a fair point to make in your report: fixing library flaws means upgrading libraries, which is a separate job.

**Step 5. Check the signature yourself (Modules 4 and 5).** In Terminal, go into the unzipped folder, then run:

```bash
openssl dgst -sha256 -verify /path/to/secureship/keys/public.pem -signature MANIFEST.sig MANIFEST.txt
shasum -a 256 -c MANIFEST.txt
```

1. The first command checks the signature on the list of fingerprints, using only your public key. It should print `Verified OK`.
2. The second command recomputes each file’s SHA-256 and compares it with the list. Every line should say `OK`.
3. Now try to cheat: open `summary.json`, change one number, and run the second command again. That file now says `FAILED`. This is the demo for your presentation: the signature protects the list, and the list protects every file.

**Step 6. Turn on the gate.** So far nothing can fail. Now give the pipeline teeth:

1. On GitHub: Settings, then Secrets and variables, then Actions, then the Variables tab, then New repository variable.
2. Name: `MAX_WEAK_HASH`. Value: `0`. Save.
3. Run the pipeline twice: once without the tick box and once with it.

The run without fixes now fails at Check the limits with a line like `FAIL Weak hash uses: found 1, allowed 0`. The run with fixes passes. A red run and a green run side by side is the clearest picture of what DevSecOps does. Do the same for the others, using your own after numbers: `MAX_CRITICAL_LIBS`, `MAX_SAST_ERRORS` and `MAX_ZAP_HIGH`. Setting each to the current count means the numbers can only stay the same or go down.

**Step 7. Optional upgrades that employers like.**

- Replace `JUICE_REF: master` with a release tag so every run tests the same code.
- Add the green status badge GitHub offers (Actions tab, the three dots, Create status badge) to the top of your README.
- Sign the shop’s Docker image with a tool called Cosign, using elliptic curve signatures (Module 3 and 5). Do this only after everything above works.

## 8. Where each syllabus topic shows up

Seven of your syllabus modules appear as working features, so you can list them in your presentation with something real to point at.

| Module and topic | Where it appears in SecureShip | What to point at in the demo |
| --- | --- | --- |
| 1. Number theory, primality, modular arithmetic | `openssl genrsa` makes your RSA key from two large primes (section 2) | Open `private.pem` info with `openssl rsa -in private.pem -text -noout`; explain that `n = p x q` and that finding primes needs a primality test |
| 2. Symmetric encryption (AES) | The HTTPS door encrypts traffic with a block cipher such as AES-256-GCM | The `cipher` and `cipher_bits` lines in `tls.json` |
| 3. Asymmetric encryption, key exchange, man-in-the-middle | RSA key pair for signing. Diffie-Hellman in the TLS handshake | The `key_exchange` line in `tls.json`. Explain why the self-signed certificate needs `curl -k`: without a trusted authority, a man in the middle could not be ruled out |
| 4. Hash functions (MD5, SHA, birthday attack) | SHA-256 fingerprints of all results. A rule and a fix for MD5 | `MANIFEST.txt`. The weak hash count before and after. The tamper demo from section 7, step 5 |
| 5. Digital signatures, X.509, PKI | RSA signature on the fingerprint list. The door’s X.509 certificate | `MANIFEST.sig` with `Verified OK`. The `issuer`, `self_signed` and `sha256_fingerprint` lines in `tls.json` |
| 6. Transport layer security (SSL/TLS) | nginx allows TLS 1.2 and 1.3 only. `check_tls.py` checks it | `ssl_protocols` in `nginx.conf` and the `tls_version` line in `tls.json` |
| 7. Web security, firewalls, intrusion detection ideas | Scans for common web mistakes. A ModSecurity firewall in front of the shop | The `attack_test.sh` output: 200 straight to the shop, 403 through the firewall |

Three honest notes so nobody can catch you out:

- You use the tools’ cryptography; you do not implement it from scratch. Your job in the presentation is to explain what each step does and why it is safe, which the line-by-line notes above help with.
- The firewall works by matching known attack patterns (signatures), which is the same basic idea as signature-based intrusion detection. Say “related to”, not “is a full intrusion detection system”.
- Module 2 stream ciphers, IDEA, RC4, ElGamal, Kerberos, PGP and S/MIME are not part of this project. Do not list them.

## 9. README, resume lines and the presentation

### The README

Recruiters open the README first. Put this in `README.md` and fill the table with your own measured numbers.

```markdown
# SecureShip

A DevSecOps pipeline that scans a deliberately vulnerable web app (OWASP Juice Shop), signs its results, and tests the app behind HTTPS and a firewall. Built for my Cryptography and Network Security course project.

## What it does
- Runs five scans on every push: secrets (Gitleaks), code (Semgrep), libraries and image (Trivy), live app (OWASP ZAP)
- Counts the findings and fails the build when a count is over a limit I set
- Fingerprints every result with SHA-256 and signs the list with an RSA key
- Starts the app behind nginx (TLS 1.2 and 1.3 only) and a ModSecurity firewall, then tests both

## Results
| Check | Before fixes | After fixes |
| --- | --- | --- |
| Weak hash uses (MD5, SHA-1) | X | Y |
| Code scan ERROR findings | X | Y |
| Critical library flaws | X | Y |
| Firewall test (shop alone / firewall) | 200 / 403 | 200 / 403 |

## How to run it
1. Fork this repo and add a repository secret named SIGN_KEY (an RSA private key)
2. Push to main, or use Run workflow and tick Apply our fixes
3. Download the secureship-reports artifact and verify it with keys/public.pem

## What I learned and the limits
- The live scan is ZAP's passive baseline mode, not a full attack
- Scans find signs of problems, not proof
- Replacing MD5 with SHA-256 helps, but passwords need a slow salted hash such as bcrypt or argon2

## Credits
OWASP Juice Shop, Gitleaks, Semgrep, Trivy, OWASP ZAP, OWASP ModSecurity Core Rule Set and nginx are other people's projects. This repo contains my pipeline, scripts, rule, firewall setup and report.
```

The Credits block matters: you are showing what you built on top of their tools, not claiming the tools.

### Resume lines

Only write numbers you measured on your own runs. Fill X and Y from your two `summary.md` files.

- Built a DevSecOps pipeline (GitHub Actions, Docker, Semgrep, Trivy, OWASP ZAP, Gitleaks) that scans on every push and blocks builds that exceed set limits.
- Wrote a custom Semgrep rule for weak hashing (MD5, SHA-1) and an automated fix, cutting findings from X to Y on OWASP Juice Shop.
- Added SHA-256 manifests and RSA digital signatures to build reports, so results can be verified later with a public key.
- Hardened the deployment with an nginx TLS 1.2/1.3 front end and a ModSecurity firewall, and wrote tests that confirm blocked attacks and certificate settings.

### Presentation order (about 8 minutes)

1. **The problem:** security checks done once at the end are late and easy to skip. Show the picture from section 1.
2. **The pipeline:** the five scans, in one sentence each.
3. **Live demo, red then green:** the run without fixes fails the limit, the run with fixes passes (section 7, step 6).
4. **Tamper demo:** verify the signature, change one number, watch the check fail.
5. **Hardened copy:** show `attack_test.sh` printing 200 and 403, and the `tls.json` details.
6. **Syllabus table:** the table from section 8, so the faculty sees the modules covered.
7. **Limits and next steps:** the honest notes from sections 1 and 8.

### Questions to prepare for

- **Why SHA-256 and not MD5?** MD5 has known collisions, so two different files can be made to share a fingerprint. SHA-256 has none known.
- **What is the difference between the hash list and the signature?** The hash list shows whether any file changed. The signature shows the list itself came from the holder of the private key and was not swapped.
- **Why is the private key safe?** It sits in GitHub’s secret store, is written to a temporary file for one step and deleted, and is never in the repository.
- **What does a self-signed certificate lack?** A trusted third party vouching for it, which is what the PKI in Module 5 provides. That is why a browser would warn and why the test uses `curl -k`.
- **Why does the firewall return 403?** A rule in the OWASP Core Rule Set recognised the script or SQL pattern in the address and the request’s total danger score passed the blocking limit.
- **What does the live scan not do?** It does not try to break in; it only watches replies for problems.

## 10. If something breaks

On GitHub, click the red step and read the last 20 lines of its log. The cause is almost always one of these. Some tool details (version numbers, setting names) can change over time, so where a fix says to check the tool’s own page, do that.

| What you see | Likely cause | What to do |
| --- | --- | --- |
| The pipeline does not start at all | The file is not at `.github/workflows/pipeline.yml`, or your main branch is called `master` | Check the path and spelling. In `pipeline.yml`, change `branches: [main]` to your branch name |
| “Invalid workflow file” with a line number | Indentation error. YAML uses spaces, never tabs, and every level moves two spaces | Open that line and align it with the lines around it |
| `unable to load key` in the signing step | The `SIGN_KEY` secret is incomplete | Run `cat private.pem \| pbcopy`, delete the secret, add it again, and paste the whole file including the BEGIN and END lines |
| `sha256sum: *.html: No such file` | The live scan did not produce `zap.html` | Read the Scan 5 log. Check that the step Make a folder for results ran and that the shop started |
| ZAP says permission denied | The results folder is not writable by ZAP | Keep the `chmod 777 reports` line from the Make a folder step |
| Trivy says too many requests, or cannot download its database | A temporary limit on the download site | Click Re-run jobs a few minutes later |
| The shop image build fails or times out | The newest Juice Shop code changed | Set `JUICE_REF` to a release tag, for example one listed on the juice-shop GitHub Releases page |
| `apply_fixes.sh` stops at the first `grep` | The file or the MD5 line has moved | Search with `grep -rn "createHash('md5')" app` and update `FILE=` |
| Weak hash count is 0 even before fixes | Semgrep did not match your rule | Clone the shop locally and run `semgrep scan --config rules/ path/to/juice-shop`. Check the indentation in `weak-hash.yml` |
| `attack_test.sh` says FAIL and the firewall returns 200 | The firewall is not blocking | Run `docker compose -f waf/docker-compose.yml logs waf`. Check the firewall image’s page on Docker Hub for the current setting names, and try a stricter paranoia level |
| The wait loop for the HTTPS door never succeeds | Missing certificate files, or the door could not reach the firewall | Run `docker compose -f waf/docker-compose.yml logs door`. Confirm `waf/certs/server.crt` and `server.key` exist |
| `check_tls.py` says `not_valid_after_utc` is missing | An old `cryptography` library | Run `pip install -U cryptography` |
| On your Mac: `no matching manifest for linux/arm64` | The image has no build for Apple chips | Add `--platform linux/amd64` after `docker run`, or `platform: linux/amd64` under that service in the compose file |

If you are stuck, copy the red step’s log and bring it back here with the name of the step. I can then point at the exact line to change.
