# Day 108: Image Security: Trivy, SBOM & Signing | দিন ১০৮: ইমেজ সিকিউরিটি

> 🔴 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 107](day-107-sast-sca-secrets.md) | [🏠 Home](../README.md) | [Day 109 ➡️](day-109-secrets-management.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Shrink attack surface with minimal base images | মিনিমাল বেস ইমেজে আক্রমণপৃষ্ঠ কমানো
- Scan images thoroughly and triage findings | ইমেজ স্ক্যান ও ট্রায়াজ
- Generate and use **SBOMs** (CycloneDX/SPDX) | **SBOM** তৈরি ও ব্যবহার
- **Sign** images keylessly with Sigstore cosign in GitHub Actions | cosign দিয়ে কী-বিহীন সাইনিং
- Attach **SLSA build provenance** and verify everything | SLSA প্রোভেন্যান্স ও যাচাই

---

## 📦 1. Why Images Need Special Care | কেন ইমেজে বিশেষ যত্ন

**English:** An image is your code **plus an entire OS userland**: shells, package managers and hundreds of libraries you never chose. Each one can carry CVEs. And between `docker push` and `kubectl apply`, how do you know the image wasn't **swapped**?
**বাংলা:** একটি ইমেজ = আপনার কোড **+ পুরো OS ইউজারল্যান্ড** — শেল, প্যাকেজ ম্যানেজার, শত শত লাইব্রেরি। প্রতিটিতে CVE থাকতে পারে। আর push থেকে deploy-এর মাঝে ইমেজ **বদলে** যায়নি — কীভাবে জানবেন?

| Question | Answer | Tool |
|----------|--------|------|
| What's inside? | **SBOM** (software bill of materials) | Syft, Trivy, BuildKit |
| Is anything vulnerable? | **Scan** image / SBOM against CVE databases | Trivy, Grype, Docker Scout |
| Who built it, and is it unchanged? | **Signature** tied to the CI identity | cosign (Sigstore) |
| How was it built? From which commit? | **Provenance** attestation (SLSA) | GitHub attestations, BuildKit |
| Only run trusted images | **Admission** verification | Kyverno (Day 110) |

```mermaid
flowchart LR
    SRC["📁 commit abc123"] --> CI["⚙️ GitHub Actions<br/>OIDC identity"]
    CI --> IMG["🐳 image@sha256:…"]
    CI --> SB["📋 SBOM"]
    CI --> SIG["✍️ signature<br/>(Fulcio cert → Rekor log)"]
    CI --> PROV["📜 provenance<br/>(repo, commit, workflow)"]
    IMG & SB & SIG & PROV --> REG[("GHCR")]
    REG --> ADM["🚪 Kyverno verifyImages"] --> RUN["☸️ runs only if verified"]
```

### Keyless signing in one paragraph | এক অনুচ্ছেদে কী-বিহীন সাইনিং

**English:** No private key to store or leak. In CI, cosign gets the job's **OIDC token** from GitHub. Sigstore's CA (**Fulcio**) issues a **10-minute certificate** for the identity *"workflow release.yml in repo you/notes-stack at ref refs/tags/v1.6.0"*. The image is signed, and the signature is recorded in the public transparency log (**Rekor**). Verifiers check: *"signed by that workflow identity, issued by GitHub's OIDC issuer"*.
**বাংলা:** কোনো প্রাইভেট কী রাখতে বা ফাঁস হওয়ার ভয় নেই। CI-তে GitHub-এর **OIDC টোকেন** দিয়ে Fulcio ১০ মিনিটের সার্টিফিকেট দেয় (পরিচয়: "এই রিপোর এই ওয়ার্কফ্লো"), সাইন হয়, Rekor-এ রেকর্ড থাকে। যাচাইকারী পরিচয় মিলিয়ে দেখে।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

Install tools | টুল ইনস্টল: [trivy](https://trivy.dev/latest/getting-started/installation/), [cosign](https://docs.sigstore.dev/cosign/system_config/installation/), [syft](https://github.com/anchore/syft#installation), and the `gh` CLI.

### Part 1: Base image comparison | পর্ব ১: বেস ইমেজ তুলনা

```bash
count() { trivy image --quiet --format json "$1" 2>/dev/null \
  | jq -r '[.Results[]?.Vulnerabilities[]?.Severity] | group_by(.) | map("\(.[0])=\(length)") | join(" ")'; }
for img in python:3.12 python:3.12-slim python:3.12-alpine gcr.io/distroless/python3-debian12 cgr.dev/chainguard/python:latest; do
  printf "%-42s %s\n" "$img" "$(count "$img")"
done
```

| Base | Has shell / pkg manager | Typical CVEs | Notes |
|------|-------------------------|--------------|-------|
| `python:3.12` | ✅ / ✅ | many | Full Debian, huge |
| `python:3.12-slim` | ✅ / ✅ | some | Our current choice: good balance |
| `python:3.12-alpine` | ✅ / ✅ | few | musl libc: some wheels must compile |
| **distroless** | ❌ / ❌ | very few | No shell → harder to exploit (and to debug: use `kubectl debug`) |
| **Chainguard / Wolfi** | ❌ / ❌ (`-dev` variants have them) | ~0 | Rebuilt daily; free tier = latest tags |

**English:** Fewer packages = fewer CVEs = less noise. With a multi-stage build (Day 032) you can build on `-slim` and run on distroless.
**বাংলা:** কম প্যাকেজ = কম CVE = কম ঝামেলা। মাল্টি-স্টেজ বিল্ডে `-slim`-এ বিল্ড করে distroless-এ চালান।

### Part 2: Scan & triage our image | পর্ব ২: আমাদের ইমেজ স্ক্যান ও ট্রায়াজ

```bash
IMG=ghcr.io/your-github-user/notes-api:1.5.0
trivy image --severity HIGH,CRITICAL $IMG                     # everything
trivy image --severity HIGH,CRITICAL --ignore-unfixed $IMG    # only what you CAN fix now | যা ঠিক করা যায়
```

`api/.trivyignore`: accepted risks, each with a reason and an expiry | গৃহীত ঝুঁকি, কারণ ও মেয়াদসহ
```text
# CVE-2024-XXXXX: affects libfoo's TLS server mode; we only use the client. Review by 2027-03-01
CVE-2024-XXXXX exp:2027-03-01
```

> 📌 The standard way to say *"this CVE doesn't affect us"* is a **VEX** document (OpenVEX/CycloneDX VEX), which Trivy can consume (`--vex`). A `.trivyignore` file is the quick local version.
> "এই CVE আমাদের প্রভাবিত করে না" বলার মানসম্মত উপায় VEX।

### Part 3: SBOMs | পর্ব ৩: SBOM

```bash
syft $IMG -o cyclonedx-json > sbom.cdx.json              # or: trivy image --format cyclonedx -o sbom.cdx.json $IMG
jq '.components | length' sbom.cdx.json                  # how many components? | কতগুলো কম্পোনেন্ট?
jq -r '.components[] | select(.name=="flask" or .name=="psycopg") | "\(.name) \(.version)"' sbom.cdx.json

# Scan the SBOM later (new CVEs published tomorrow!) without pulling the image | পরে SBOM স্ক্যান
trivy sbom sbom.cdx.json --severity HIGH,CRITICAL
```

**English:** When the next "Log4Shell" hits, the question is *"which of our 200 images contain library X?"*. With SBOMs stored per release, that's a `grep`, not a week of panic. Many regulations and enterprise customers now **require** SBOMs.
**বাংলা:** পরবর্তী "Log4Shell"-এ প্রশ্ন: "আমাদের কোন ইমেজে লাইব্রেরি X আছে?" — SBOM থাকলে উত্তর এক `grep`।

### Part 4: Sign, attest and record provenance in CI | পর্ব ৪: CI-তে সাইন ও প্রোভেন্যান্স

Edit the `image` job in `~/notes-stack/.github/workflows/release.yml` (Day 044) | `image` জব পরিবর্তন করুন:

```yaml
    permissions:
      contents: read
      packages: write
      security-events: write
      id-token: write          # 🆕 OIDC token for keyless signing | কী-বিহীন সাইনিং
      attestations: write      # 🆕 GitHub artifact attestations
```

Give the push step an `id` and add steps after it | push ধাপে `id` দিন ও পরে ধাপ যোগ করুন:
```yaml
      - name: Push | পুশ
        id: push                                   # 🆕
        uses: docker/build-push-action@v6
        with:
          # … unchanged …

      - uses: sigstore/cosign-installer@v3         # 🆕

      - name: Sign image (keyless) | কী-বিহীন সাইন
        env:
          IMAGE: ${{ env.REGISTRY }}/${{ env.OWNER }}/notes-${{ matrix.service }}
          DIGEST: ${{ steps.push.outputs.digest }}
        run: cosign sign --yes "${IMAGE}@${DIGEST}"          # sign the DIGEST, never a tag

      - name: Generate SBOM | SBOM তৈরি
        uses: anchore/sbom-action@v0
        with:
          image: ${{ env.REGISTRY }}/${{ env.OWNER }}/notes-${{ matrix.service }}@${{ steps.push.outputs.digest }}
          format: cyclonedx-json
          output-file: sbom.cdx.json
          upload-artifact: false

      - name: Attest SBOM | SBOM সংযুক্ত
        env:
          IMAGE: ${{ env.REGISTRY }}/${{ env.OWNER }}/notes-${{ matrix.service }}
          DIGEST: ${{ steps.push.outputs.digest }}
        run: cosign attest --yes --type cyclonedx --predicate sbom.cdx.json "${IMAGE}@${DIGEST}"

      - name: Build provenance (SLSA) | প্রোভেন্যান্স
        uses: actions/attest-build-provenance@v2
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.OWNER }}/notes-${{ matrix.service }}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```

> ⚠️ GHCR image names must be **lowercase**. If your GitHub username has capitals, set `OWNER` to a lowercased value (e.g. a step with `echo "OWNER=${GITHUB_REPOSITORY_OWNER,,}" >> $GITHUB_ENV`).
> GHCR-এ নাম ছোট হাতের হতে হবে।

```bash
cd ~/notes-stack && git add .github && git commit -m "ci: sign images, sbom attestation, slsa provenance" && git push
git tag v1.6.0 && git push origin v1.6.0          # a release to sign | সাইন করার জন্য রিলিজ
```

### Part 5: Verify like a skeptic | পর্ব ৫: সন্দেহবাদীর মতো যাচাই

```bash
IMG=ghcr.io/your-github-user/notes-api:1.6.0
ID='^https://github.com/your-github-user/notes-stack/\.github/workflows/release\.yml@refs/(heads/main|tags/v.*)$'

cosign verify $IMG \
  --certificate-identity-regexp "$ID" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com | jq '.[0].optional | {Subject, Issuer}'
# Verification for ghcr.io/… -- The following checks were performed: … ✅

cosign verify-attestation $IMG --type cyclonedx \
  --certificate-identity-regexp "$ID" --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  | jq -r '.payload' | base64 -d | jq '.predicate.components | length'

gh attestation verify oci://$IMG --owner your-github-user      # SLSA provenance: repo, workflow, commit ✅

# ❌ Negative test: wrong identity must FAIL | ভুল পরিচয়ে ব্যর্থ হওয়া উচিত
cosign verify $IMG --certificate-identity-regexp '^https://github.com/evil/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com || echo "rejected ✅"
```

### Part 6: Deploy by digest | পর্ব ৬: digest দিয়ে ডিপ্লয়

**English:** Tags are mutable; digests are not. Make the Day 098 bump job pin **tag + digest**, so Git records exactly which bytes run:
**বাংলা:** ট্যাগ বদলানো যায়, digest যায় না। Day 098-এর বাম্প জবে **ট্যাগ + digest** পিন করুন:

```bash
# in gitops-bump, after resolving the digest (e.g. `docker buildx imagetools inspect` or a job output)
kustomize edit set image "notes-api=ghcr.io/you/notes-api:1.6.0@sha256:<digest>"
# → images: [{ name: notes-api, newName: ghcr.io/you/notes-api, newTag: 1.6.0, digest: sha256:… }]
```

---

## ✅ Exercises | অনুশীলন

1. Convert the api Dockerfile's runtime stage to **distroless** (or Chainguard) Python. What breaks (health check? shell in the CMD?) and how do you fix it? | distroless-এ রূপান্তর।
2. Make the release **fail** if the image has fixable CRITICAL CVEs (it already scans; check `exit-code` and `ignore-unfixed`). | CRITICAL-এ ব্যর্থ।
3. Store SBOMs for every release as GitHub release assets, then write a script that answers "which releases contain `urllib3 < 2.2`?". | SBOM সংরক্ষণ ও খোঁজা।
4. Explain SLSA levels 1–3 and which level your pipeline reaches now. | SLSA স্তর।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you secure container images end to end? | ইমেজ সুরক্ষা কীভাবে?
2. What is an SBOM and why do organizations require it? | SBOM কী?
3. How does keyless signing with Sigstore work? | কী-বিহীন সাইনিং কীভাবে কাজ করে?
4. Why sign and deploy by digest instead of tag? | কেন digest?
5. Distroless vs Alpine vs slim: trade-offs? | ট্রেড-অফ?

## 📚 Resources | রিসোর্স

- [Sigstore / cosign](https://docs.sigstore.dev/) · [Fulcio](https://docs.sigstore.dev/certificate_authority/overview/) · [Rekor](https://docs.sigstore.dev/logging/overview/)
- [GitHub artifact attestations](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations)
- [SLSA levels](https://slsa.dev/spec/v1.0/levels)
- [CycloneDX](https://cyclonedx.org/) · [SPDX](https://spdx.dev/) · [Syft](https://github.com/anchore/syft)
- [Distroless](https://github.com/GoogleContainerTools/distroless) · [Chainguard Images](https://images.chainguard.dev/)

---

[⬅️ Day 107](day-107-sast-sca-secrets.md) | [🏠 Home](../README.md) | [Day 109 ➡️](day-109-secrets-management.md)
