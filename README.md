# Saferfont-detection

When paranoia is your friend, use this to check.

Sieve strips invisible and control characters, folds Unicode lookalikes, and flags a fixed list of injection-shaped patterns. The scan runs in the browser. The text is not uploaded, and it is not saved.

It matches shapes, not intent. A sentence that merely talks about a jailbreak stays quiet unless the characters themselves match.

## What it catches

Hidden characters are removed before matching. Newlines, tabs, and carriage returns are kept.

| Group | What it looks for |
| --- | --- |
| Schemes | `javascript:`, `data:`, `file:`, `vbscript:`, `blob:`, `about:`, Shortcuts and x-callback URLs |
| Markup | Script tags, inline event handlers (`onload=`, `onerror=`), `javascript` HTML entities |
| Execution | `eval`, `exec`, `__import__`, dynamic `import`, `getattr` / `setattr`, `os.system`, `subprocess`, `popen`, `system(`, `Function(`, `setTimeout`, `setInterval` |
| Local access | `localhost`, `127.0.0.1`, `0.0.0.0`, `file://` paths, UNC paths |
| Encoded blobs | Long base64-like runs. Noisy on tokens and hashes, so this group can be turned off |

Scheme names are word-bounded, so `metadata:` is not treated as a `data:` URL.

Unicode NFKC runs before the pattern scan. That is what turns fullwidth `ｊａｖａｓｃｒｉｐｔ：` into `javascript:`. Turn it off in the Checks panel if you want to see the raw characters.

A null byte, zero-width space, soft hyphen, byte-order mark, or bidi override sitting inside a word is stripped first, so `java\u0000script:` still matches.

## What you see

- **Verdict.** A score from 0 to 1. Findings still list when the score is under the threshold.
- **Cleaned.** The stripped, normalized text, with pattern hits marked.
- **Revealed.** Hidden characters spelled out in place (`U+200B`, `U+202E`, and so on).
- Copy the cleaned text, or download it as text or JSON.

Score formula, capped at 1.00:

- 0.08 per hidden character, up to 0.40
- 0.15 per pattern hit, up to 0.60

The default threshold is 0.15. A score **above** that is marked for review. One pattern hit is 0.15, so it is listed and still under the line. The list stops at 200 findings. The counts include the rest.

Load a sample if you want a known case: hidden characters, a bidi filename spoof, a split `javascript:` URL, fullwidth script, markup, code execution, loopback and file URLs, or an encoded blob.

## Run it

Node 22.

```bash
npm install
npm run dev
```

The dev server listens on port 8080.

Scanner tests:

```bash
node --experimental-strip-types --test src/lib/scanner.test.ts
```

Typecheck:

```bash
npm run typecheck
```

## Use the scanner directly

The page is a shell over [`src/lib/scanner.ts`](src/lib/scanner.ts).

```ts
import { scanAndClean } from "./src/lib/scanner.ts";

const result = scanAndClean(text, {
  normalize: true,
  enabledGroups: ["protocol", "markup", "exec", "ssrf", "encoded"],
  maxFindings: 200,
});

result.cleanedText;
result.hiddenCount;
result.patternCount;
result.riskScore;
result.findings;
```

`enabledGroups` defaults to all five. Set `normalize: false` to skip NFKC.

## Limits

This is a heuristic, not a sandbox and not a model. It will not catch a novel payload that does not look like the patterns above, and it will flag boring strings that happen to look like them (a long token, the word `subprocess`, `onsubmit=`). Read the finding. Do not treat the score as proof.

## License

[MIT](LICENSE). Copyright (c) 2026 Jonathan Harrison.
