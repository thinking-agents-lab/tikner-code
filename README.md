# Tikner Code (Research Preview)

![](https://img.shields.io/badge/Node.js-18%2B-brightgreen?style=flat-square) [![npm]](https://www.npmjs.com/package/@thinking-agents-lab-ai/tikner-code)

[npm]: https://img.shields.io/npm/v/@thinking-agents-lab-ai/tikner-code.svg?style=flat-square

[npm]: https://img.shields.io/npm/v/@thinking-agents-lab-ai/tikner-code.svg?style=flat-square

Tikner Code writes infrastructure from your terminal. Describe what you need, and it writes the Terraform and the CI pipeline (GitHub Actions or GitLab CI), validates them (terraform, a security scan with checkov or trivy, gitleaks for secrets), and opens the pull or merge request. It also reviews infrastructure changes, triages issues and answers questions about your repository.

Some of its key capabilities include:

- Write and change Terraform and CI pipelines from a request, with a plan you confirm first
- Validate them: `terraform validate`, a security scan and a secret scan, before anything is written
- Commit, push and open the pull request (GitHub) or merge request (GitLab, including a company's own), then follow its pipeline
- Answer questions about your infrastructure's code

Still coming: running commands and tests (the `Bash` tool) and changes to application code. Tikner works on infrastructure files only for now.

## Get started

<ol>
  <li>
    Install it: <code>npm install -g @thinking-agents-lab-ai/tikner-code@beta</code> (0.0.2 is in beta: without <code>@beta</code>, npm installs 0.0.1, which has no <code>tikner login</code>)
  </li>
  <li>
    Log in with your Tikner key: <code>tikner login</code>. Tikner checks the key with its proxy (<code>https://api.thinkingagentslab.com</code>) and keeps it. In CI, set <code>THINKING_AGENTS_LAB_API_KEY</code> instead.
  </li>
  <li>
    Check the installation: <code>tikner doctor</code>
  </li>
  <li>
    Navigate to your repository and run <code>tikner</code>
  </li>
</ol>

## Plugins

Thinking Agents Lab's Tikner Code plugins are developed in [tikner-plugins-official](https://github.com/thinking-agents-lab/tikner-plugins-official). See the [plugins directory](./plugins/README.md) for more about plugins.

## Use it

```bash
tikner                                      # a conversation about this repository
tikner -p "a private storage account on Azure for invoices"            # one request: the plan, the files, their validation
tikner -p "a private storage account on Azure for invoices" --write    # the same, and write the files
tikner -p "a private storage account on Azure for invoices" --pr --watch  # write, open the pull request, follow its pipeline
tikner validate                             # validate the Terraform already in the repository
```

**In a conversation** (`/help` lists them):

| Command                    | What it does                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------- |
| `/diff`, `/write`, `/undo` | The changes of the last files; write them; put the files back                               |
| `/commit`, `/push`         | Commit the files Tikner wrote, and only them, on a branch that is not the main one; push it |
| `/pr` (`/mr`)              | Commit, push and open the pull or merge request                                             |
| `/pipeline`                | Follow the branch's pipeline; when a job fails, why and a correction                        |
| `/validate`, `/init`       | Validate the Terraform; write a first `TIKNER.md`                                           |
| `/login`, `/logout`        | Change the Tikner key                                                                       |
| `/bug`                     | Prepare a GitHub issue, filled in with your version and system (nothing is sent)            |

**Other commands**

| Command                                          | What it does                                                                                                 |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `tikner login`, `tikner logout`                  | Keep or forget your Tikner key                                                                               |
| `tikner connect github`, `tikner connect gitlab` | Check a token (its rights and the repository's access) and keep it; `tikner disconnect` forgets it           |
| `tikner doctor`                                  | Check the installation, the model's proxy, the check tools, git, the remote and the token                    |
| `tikner mcp add`, `add-json`, `list`, `remove`   | The MCP servers Tikner uses                                                                                  |
| `tikner mcp serve`                               | Tikner as an MCP server, for other agents                                                                    |
| `tikner plugin install <owner>/<repo> <plugin>`  | Install a plugin's skills, commands, agents and MCP servers ([marketplace](.tikner-plugin/marketplace.json)) |

**What Tikner holds to when it publishes:** it asks before each push (except with `--pr`), never pushes to the main branch nor forces a push, commits nothing that failed validation or holds a secret, never shows the token, and never deploys: it follows the pipeline, you approve in GitHub or GitLab. Your own git does the commit: your name, your signature, your hooks.

**In GitHub Actions**, use [tikner-code-action](https://github.com/thinking-agents-lab/tikner-code-action) (`@tikner` in issues and pull requests) or [tikner-code-base-action](https://github.com/thinking-agents-lab/tikner-code-base-action) (your own workflow).

### Research Preview

We're launching Tikner Code as a beta product in research preview to learn directly from developers about their experiences collaborating with AI agents. Our aim is to learn more about how developers prefer to collaborate with AI tools, which development workflows benefit most from working with the agent, and how we can make the agent experience more intuitive.

This is an early version of the product experience, and it's likely to evolve as we learn more about developer preferences. Tikner Code is an early look into what's possible with agentic coding, and we know there are areas to improve. We plan to enhance tool execution reliability, support for long-running commands, terminal rendering, and Tikner's self-knowledge of its capabilities -- as well as many other product experiences -- over the coming weeks.

### Reporting Bugs

We welcome feedback during this beta period. Use the `/bug` command to report issues directly within Tikner Code, or file a [GitHub issue](https://github.com/thinking-agents-lab/tikner-code/issues).

### Data collection, usage, and retention

When you use Tikner Code, we collect feedback, which includes usage data (such as code acceptance or rejections), associated conversation data, and user feedback submitted via the `/bug` command.

#### How we use your data

We may use feedback to improve our products and services, but we will not train generative models using your feedback from Tikner Code. Given their potentially sensitive nature, we store user feedback transcripts for only 30 days.

If you choose to send us feedback about Tikner Code, such as transcripts of your usage, Thinking Agents Lab may use that feedback to debug related issues and improve Tikner Code's functionality (e.g., to reduce the risk of similar bugs occurring in the future).

### Privacy safeguards

We have implemented several safeguards to protect your data, including limited retention periods for sensitive information, restricted access to user session data, and clear policies against using feedback for model training.
