# meshru plugin for Claude

meshru plugin for Claude: Islamic finance (Shariah) compliance screening for BIST and US stocks and funds. Requires a meshru Ravi subscription; sign up at meshru.com. Not investment advice.

## What it does
- Connects Claude to the meshru MCP server (`https://meshru.com/mcp`). On first use Claude opens the meshru sign-in page (OAuth); no API key is needed.
- Adds a rules skill so Claude answers with meshru data correctly: no investment advice, official screening results instead of self-computed ratios, sources cited.
- Commands: `/meshru:uygunluk THYAO` (stock compliance), `/meshru:fon KZL` (fund), `/meshru:liste katılım endeksi` (lists and counts), `/meshru:kap ASELS temettü` (KAP disclosures).

## Requirements
A meshru account with a Ravi subscription. Sign up at https://meshru.com.

## Install
- Claude Code: `/plugin marketplace add meshrufin/meshru-claude-plugin`, then `/plugin install meshru@meshru`. Connect with `/mcp` > meshru.

## Privacy and disclaimer
Privacy policy: https://meshru.com/gizlilik-politikasi. meshru data is for information only. It is not investment advice and not a fatwa.

---

# meshru Claude eklentisi (Türkçe)

BIST ve ABD hisseleri ile fonların katılım finansına (faizsiz, İslami finans) uygunluğunu Claude'dan sorgulayın. meshru Ravi paketi gerektirir; meshru.com üzerinden üye olabilirsiniz. Yatırım tavsiyesi değildir.

- Kurulum (Claude Code): `/plugin marketplace add meshrufin/meshru-claude-plugin`, sonra `/plugin install meshru@meshru`.
- Komutlar ve ayrıntılar: [plugins/meshru/README.md](plugins/meshru/README.md).
