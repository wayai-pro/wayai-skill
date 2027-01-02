# Documents: policies, manuals, price lists, an FAQ

Open this when an agent must read the organization's documents. They go into a [skill](#put-documents-into-a-skill) of the hub.
Business records, such as customers, orders and bookings, go into a [Postgres base](postgres-bases.md), which holds no library of
documents; a file on a record, such as a photo of an order, has [a column there](postgres-bases.md#files-of-a-conversation).

## Put documents into a skill

1. **Make one skill for each subject**, with the documents as its files:
   ```
   wayai-ws/hubs/<hub>/skills/company-policies/
   ├── SKILL.md                  # says what is here and when to read it
   └── references/
       ├── refunds.md
       └── price-list.pdf
   ```
   ```markdown
   ---
   name: company-policies
   description: Acme's refund policy and price list. Read it before you answer about a refund or a price.
   ---
   - Refunds: `skills/company-policies/references/refunds.md`
   - Prices: `skills/company-policies/references/price-list.pdf`
   ```
2. **Declare it and link it**: in `hub.yaml` under `skills:`, and in `skills:` of each agent that reads it
   ([skills.md](../skills.md#skills-block-in-hubyaml)).
3. **Give the agent `list_files` and `read_file`**, and name the path in its instructions: "For refunds, read
   `skills/company-policies/references/refunds.md`."
4. **Push the hub.** The documents go to production with the hub, when it is published.

- **Prefer Markdown.** A file is at most 10 MB.
- **An agent only reads a skill.** A person changes the file and pushes.
- **An agent that talks to customers may tell them anything in its skills.** What they may not read goes into a skill that this
  agent is not linked to.
- **Several hubs, the same documents:** make it a skill of the organization (`wayai org pull`, `wayai org push`).
- **A page does not read a skill.** Write a short text into the page itself.
