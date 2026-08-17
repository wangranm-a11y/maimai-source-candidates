# Maimai Candidate Sourcing Skill

An agent Skill for sourcing recruiting candidates in Maimai Talent Bank through a user's authenticated browser session.

It guides an agent to select the correct role, apply role-specific filters, inspect candidate profiles and online resumes, build an evidence-based shortlist, request candidate-specific approval, and contact only approved candidates.

## Safety Defaults

- Reviews the full profile and available resume before shortlisting.
- Treats platform filters as retrieval aids, not verified facts.
- Requires candidate-specific user approval before first outreach.
- Sends individually and checks prior message history.
- Does not persist resumes, private contact details, or candidate data.
- Does not bypass login, CAPTCHA, risk controls, or platform limits.

## Requirements

- Access to Maimai Talent Bank.
- A browser-control capability that can reuse the user's authenticated session.
- The browser-control Skill available in the installing agent's environment.

The Skill describes the workflow but does not bundle credentials, browser automation binaries, or a Maimai API.

## Install

### Codex Skill Installer

Ask Codex:

```text
Install the skill from https://github.com/wangranm-a11y/maimai-source-candidates
```

### Git Clone

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/wangranm-a11y/maimai-source-candidates.git \
  ~/.codex/skills/maimai-source-candidates
```

Restart the agent or start a new session after installation so the Skill is discovered.

## Example

```text
Use $maimai-source-candidates to find senior data engineers in Shanghai. Review their full profiles and show me the shortlist first. Do not contact anyone until I approve candidates by name.
```

## Repository Structure

```text
maimai-source-candidates/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## Notes

- Search criteria are supplied by the user, JD, or the installing organization's policy. The public Skill does not hard-code company-specific hiring rules.
- Maimai UI labels and page structure may change, so the agent must re-observe the page after meaningful actions.
- Users are responsible for platform terms, recruiting laws, privacy requirements, and outreach authorization in their jurisdiction.

## License

MIT
