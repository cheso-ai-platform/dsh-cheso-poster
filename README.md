# Cheso Poster × DeepSeek Harness

English | [简体中文](README.zh.md)

Use [Cheso](https://cheso.ai) in DeepSeek Harness to design posters for events, promotions, and campaigns. Preview the result in DeepSeek Harness and continue editing in Cheso.

## Installation and usage

Requires DeepSeek Harness 0.2.1-rc.1 or later with the Web profile.

```sh
dsh plugin --profile web add dsh-cheso-poster
```

Open **Plugins → Cheso Poster**, connect your Cheso account, and describe the poster you want to design. Open the artifact card to preview the result.

## Example prompts

- **Event poster**. Attach the event details and ask “Design a vertical poster with the event title, date, and venue easy to scan. Leave a space for the registration QR code.”
- **Promotion poster**. Attach product photos and approved offer copy, then ask “Design a promotional poster that highlights the offer, its end date, and how to order.”
- **Recruitment poster**. Attach the recruitment brief and ask “Create a campus recruitment poster that clearly shows who can apply, the deadline, and where to sign up.”

## Features

- Create tasks, wait for results, and view finished files. When Cheso asks a question, DSH shows the question and options and waits for you to answer or skip it.
- Results appear in an artifact card at the end of the turn. Click a file to preview it in the right sidebar.
- Tasks run entirely on Cheso. DSH stores only the conversation, sign-in authorization, and short-lived preview URLs.

| Tool | Purpose |
| --- | --- |
| `cheso_create` | Create a task and immediately return its `task_id` |
| `cheso_wait` | Wait for a task, pause for your response when Cheso asks a question, and return a card linking to the finished files |
| `cheso_stop` | Stop a running Cheso task |
| `cheso_project_files` | List files in an existing project by project ID or full project URL |
| `cheso_login` / `cheso_login_wait` | Show the authorization card, then check sign-in status |
| `cheso_whoami` | Show the signed-in account and credit balance |
| `cheso_logout` | Clear authorization for the current site and ask Cheso to revoke it |
