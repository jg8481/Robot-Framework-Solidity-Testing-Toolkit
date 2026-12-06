# Alchemy MCP AI Agent Tools

A Robot Framework + DataDriver workflow that runs the Alchemy MCP Server's
["Example Prompts"](https://github.com/alchemyplatform/alchemy-mcp-server/blob/26e248d8f11729d0ff8f0512d7196671ce7e3a27/README.md#example-prompts)
through a [Codename Goose](https://goose-docs.ai/) AI Agent powered by a **local Ollama model**.

This folder mirrors the design of `Robot-Framework-AI-Agent-Datadriver`, but every prompt is handled
by the **local Goose CLI on this machine** (no cloud LLM providers and no Docker). Goose
reaches Alchemy's blockchain APIs through
[Alchemy's hosted MCP Server](https://www.alchemy.com/docs/alchemy-mcp-server) (`https://mcp.alchemy.com/mcp`),
which is registered as a Goose remote `streamable_http` extension in `automation-resources/config.yaml`.

> **Alchemy retired its local MCP Server.** Its source code was removed from
> [alchemyplatform/alchemy-mcp-server](https://github.com/alchemyplatform/alchemy-mcp-server), and Alchemy set
> September 30, 2026 as the date the `@alchemy/mcp-server` npm package stops working. This folder now uses the
> hosted server instead, so there is nothing to build locally. The hosted server signs you in with your Alchemy
> account (OAuth) instead of an API key.

The prompts are driven from a [robotframework-datadriver](https://github.com/Snooz82/robotframework-datadriver)
CSV file (`agent-instructions/alchemy-mcp-example-prompts.csv`) and filtered with Robot Framework tags.

---

## 1. Technical requirements

Install these once before running anything. Everything below was built and tested on macOS, but it
also works on Linux.

- **Homebrew** (macOS) -> https://brew.sh/
- **Python 3** -> https://www.python.org/downloads/
- **Ollama** (local LLM runtime) -> https://ollama.com/download
- **Codename Goose** (AI agent CLI) -> https://goose-docs.ai/docs/getting-started/installation
- **An Alchemy account** (free) with at least one app -> https://www.alchemy.com/

> The `Get-Codename-Goose-AI-Agent-And-Build-Alchemy-MCP-Server` command below will install the Ollama app,
> the Goose CLI, and pull the default `qwen2.5:14b` model for you.
> You still need Homebrew and Python 3 in place first.

---

## 2. One-time setup

Run all commands from the toolkit root (the folder that contains `start-solidity-qa-workflows.sh`):

```bash
cd /path/to/Robot-Framework-Solidity-Testing-Toolkit
```

Install Goose + Ollama and pull the default model:

```bash
bash ./start-solidity-qa-workflows.sh Get-Codename-Goose-AI-Agent-And-Build-Alchemy-MCP-Server
```

This command:

1. Installs the official Ollama macOS app (`brew install --cask ollama-app`) and starts `ollama serve` from it.
2. Installs the Codename Goose CLI.
3. Pulls the default `qwen2.5:14b` model used by `automation-resources/config.yaml`.

> The command name still ends in `Build-Alchemy-MCP-Server` so existing instructions keep working, but
> there is nothing to build anymore, because Alchemy hosts the MCP Server.

> Already have Goose, the Ollama app, and `qwen2.5:14b`? You can skip this command.

> Want a different model (for example `qwen3`)? Run `ollama pull qwen3` and change the `GOOSE_MODEL`
> value in `alchemy-mcp-ai-agent-tools/automation-resources/config.yaml` to match.

---

## 3. Sign in to Alchemy (one time)

The hosted Alchemy MCP Server uses OAuth instead of an API key. The first time Goose connects to it
(normally during your first `Run-Datadriven-Alchemy-MCP-Local-AI-Tasks` run), Goose opens your browser so you
can sign in to your Alchemy account and approve access. Finish the sign-in within a few minutes, because each
prompt has a 240 second time limit (`LLM_TIME_CONSTRAINT`).

Goose saves the sign-in in its secret storage (the macOS Keychain on a Mac), so later runs connect without
asking again.

Most hosted Alchemy tools also need a **selected Alchemy app**. If your account has a single app, the hosted
server tells the agent to select it automatically. If you have several apps, the agent lists them and asks
which one to use instead of answering the prompt. Pick one once, and the hosted server remembers it for later
runs (for up to 90 days):

```bash
# Shows your Alchemy app IDs and names (and signs you in first if needed)
goose run --no-session -t "Call the alchemy__list_apps tool"

# Selects the app the hosted server should use
goose run --no-session -t "Call the alchemy__select_app tool with app_id <APP_ID>"
```

> These `goose run` commands use the Goose config that the run command writes, so run
> `Run-Datadriven-Alchemy-MCP-Local-AI-Tasks` at least once first. They print the sign-in link
> (`If the browser did not open, authorize alchemy at: ...`) right in your terminal, which helps
> if the browser does not open during a Robot Framework run. Start Ollama first if it is not running
> (the run command stops it when it finishes).

> **`ALCHEMY_API_KEY` is not used by these tasks.** The hosted server does not accept Alchemy API keys,
> and the Goose config template contains no key or other secret.

---

## 4. Run the datadriven Alchemy MCP prompts

General form (the tag selects which prompts run):

```bash
bash ./start-solidity-qa-workflows.sh Run-Datadriven-Alchemy-MCP-Local-AI-Tasks <ROBOT_FRAMEWORK_TAG>
```

Examples:

```bash
# Run only the token-price prompt
bash ./start-solidity-qa-workflows.sh Run-Datadriven-Alchemy-MCP-Local-AI-Tasks Prices

# Run all three price-history prompts
bash ./start-solidity-qa-workflows.sh Run-Datadriven-Alchemy-MCP-Local-AI-Tasks PriceHistory

# Combine tags with Robot Framework tag logic (OR / AND / NOT)
bash ./start-solidity-qa-workflows.sh Run-Datadriven-Alchemy-MCP-Local-AI-Tasks PriceHistoryORTokens
```

### Available tags (mapped to the Alchemy "Example Prompts")

| Tag            | Prompt | Hosted Alchemy MCP tools for this prompt |
| -------------- | ------ | ---------------------------------------- |
| `Prices`       | What is the current price of Bitcoin and Ethereum? | `getTokenPricesBySymbol` |
| `NFTs`         | Show me the NFTs owned by the wallet 0xd8dA...6045 on Ethereum. | `getNFTsForOwner` |
| `Tokens`       | What are 5 of the ERC-20 tokens that wallet 0xd8dA...6045 holds across Ethereum and Base? Show each token name and symbol. | `getTokensByAddress` |
| `Transactions` | Get me the 5 most recent transactions for 0xd8dA...6045 on Ethereum. | `getAssetTransfers` |
| `PriceHistory` | Ethereum price history since January 1st of the current year (daily), Bitcoin last week (hourly), ETH past month. | `getHistoricalTokenPrices` |
| `Transfers`    | What are the 5 most recent ERC-20 transfers sent to address 0xd8dA...6045 on Ethereum from any sender? | `getAssetTransfers` |

> The wallet prompts use the public address of vitalik.eth (`0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045`),
> so they return live on-chain data. They are tightened versions of the Alchemy README prompts: they name the
> network, ask for only the 5 most recent items, and ask for token names and symbols. This keeps the answers
> small and accurate enough for a local model. To query a different wallet, replace the address in
> `agent-instructions/alchemy-mcp-example-prompts.csv`, and keep commas out of the prompts, because DataDriver
> reads that file as CSV.
>
> The Ethereum price history prompt says `January 1st ${CURRENT_YEAR}`. Robot Framework fills in the current
> year at run time (the variable is defined in `robotframework-alchemy-mcp-local-ai-agent.robot`). Without it,
> the local model assumes an older year and asks for more than the 365 daily price points the API allows.

What a passing run returns (the data is live, so the exact values change over time):

- `Prices`: the current USD price of Bitcoin and Ethereum.
- `NFTs`: NFTs the wallet owns, with their names and contract addresses.
- `Tokens`: 5 ERC-20 tokens the wallet holds on Ethereum or Base, with each token's name and symbol.
- `Transactions`: the wallet's 5 latest transactions on Ethereum, with transaction hashes and ETH amounts.
- `PriceHistory`: price points for each requested date range and interval.
- `Transfers`: the 5 latest ERC-20 transfers the wallet received on Ethereum, with the token, sender, and amount.

> The local model sometimes misstates numbers in its summary (for example token balances, or block numbers
> converted from hex). Check important values in a block explorer such as https://etherscan.io/.

What the run command does:

1. Stops any leftover `goose`/`ollama` processes.
2. Copies this folder's Goose config and permission templates to `~/.config/goose/config.yaml` and
   `~/.config/goose/permission.yaml`. No API key or other secret is written to them.
3. Updates the Goose CLI (`goose update`), starts Ollama from the official app, and creates a Python
   virtualenv, installing `automation-resources/requirements.txt`.
4. Runs `robotframework-alchemy-mcp-local-ai-agent.robot` with `--variable INCLUDED_TAG:<TAG>`.
5. Stops `goose`/`ollama` when finished.

A prompt does not pass when Goose could not start the `alchemy` extension (for example before you finish the
Alchemy sign-in), instead of passing with an answer that never had the Alchemy tools. Because the run command
uses `--skiponfailure` with your tag, Robot Framework reports those prompts as skipped.

---

## 5. How the hosted Alchemy MCP Server is wired into Goose

`automation-resources/config.yaml` registers the hosted server as a Goose remote extension
([Goose MCP server extension docs](https://goose-docs.ai/docs/getting-started/using-extensions#mcp-servers)):

```yaml
  alchemy:
    name: alchemy
    display_name: Alchemy MCP Server
    uri: https://mcp.alchemy.com/mcp
    enabled: true
    type: streamable_http
    timeout: 300
    available_tools:
      - list_apps
      - select_app
      - list_chains
      - getTokenPricesBySymbol
      # ...the rest of the read-only tools from the table above
```

- `type: streamable_http` and `uri` connect Goose to the hosted server over Streamable HTTP.
- No `headers`, `envs`, or API key are needed, because Goose handles the OAuth sign-in itself.
- `available_tools` limits the agent to the app selection tools (`list_apps`, `select_app`) and the read-only
  data tools the example prompts need, out of the 160+ tools the hosted server offers. This keeps the tool list small enough for a local model and hides Alchemy's
  account and write tools (for example `create_app` or `delete_webhook`).
- `getTokenBalancesByAddress` is left out on purpose. It returns raw balances without token names or symbols,
  and the local model then invented token names. `getTokensByAddress` returns the same holdings with each
  token's name, symbol, and formatted balance.
- `automation-resources/permission.yaml` lists the same tools under `always_allow` and those account and
  write tools under `never_allow`. Goose only applies these lists in its approval modes. With
  `GOOSE_MODE: auto` (the default in `config.yaml`), `available_tools` is what restricts the agent.

---

## 6. Where to find the results

- **Per-prompt agent reports (Markdown):**
  `alchemy-mcp-ai-agent-tools/automation-resources/ai-agent-output-collector/ai-agent-output/alchemy-mcp-agent-report<N>-<TIMESTAMP>.md`
- **Robot Framework log/output:**
  `alchemy-mcp-ai-agent-tools/logs/robotframework-alchemy-mcp-local-ai-agent-log.html`
  and `...-output.xml`
- **Ollama status snapshot:**
  `alchemy-mcp-ai-agent-tools/automation-resources/ai-agent-output-collector/ollama-output.log`

---

## 7. See all available commands

```bash
bash ./start-solidity-qa-workflows.sh -h
```

---

## 8. Troubleshooting

- **"Failed to start extension 'alchemy'" (for example `Auth required`)** — Goose could not sign in to the
  hosted Alchemy MCP Server. Run the tasks again and finish the browser sign-in, or sign in with the
  `goose run` command from section 3, which prints the sign-in link in your terminal.
- **The agent lists your Alchemy apps and asks which one to use** — no Alchemy app is selected for the
  hosted server yet (or the selection expired). Select one with the commands in section 3, then run the tasks again.
- **Ollama warnings / no `NAME` listed** — confirm Ollama is installed and that you pulled a model
  (`ollama pull qwen2.5:14b`). See https://goose-docs.ai/docs/getting-started/providers#local-llms
- **Model quirks with tool calling** — open models vary in MCP tool-calling reliability. If a prompt
  stalls, try a different model (e.g. `qwen3`) and update `GOOSE_MODEL` in `config.yaml`.
