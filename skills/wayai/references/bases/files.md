# Documents: policies, manuals, price lists, an FAQ

Open this when an agent or a page must read the organization's documents. **New documents go into a
[skill](#put-documents-into-a-skill) of the hub.** Business records, such as customers, orders and bookings, go into a
[Postgres base](postgres-bases.md), which does not hold a library of documents yet.

The rest of this page is for an organization that has a **knowledge base** already: a base of the
[earlier form](README.md#a-base-of-the-earlier-form) that holds files and nothing else. It keeps working, and no new one can be made.
An agent reads its files at `data/<file type>/<path>` with `list_files` and `read_file`, through a
[Base Toolset](../connections.md#base-toolset) connection.

## Table of Contents
- [Put documents into a skill](#put-documents-into-a-skill)
- [A knowledge base that is there](#set-it-up): [use it in a hub](#set-it-up), [file types](#file-types), [its documents as a folder](#keep-the-documents-as-a-folder), [file tools](#file-tools), [refresh its preview](#refresh-the-previews-documents), [good to know](#good-to-know)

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

## Set it up

To use a knowledge base that is there in one more hub:

1. **Pull its preview**: `wayai pull bases/knowledge--dev` makes its folder, `wayai-ws/bases/knowledge--dev/`.
2. **Look for a toolset that reads the files you need.** Where there is none, write it, with its file type, and push them:
   ```yaml
   # file-types/policies.yaml
   id: policies
   name: Policies
   shared: true          # needed when a customer-facing agent or a user page reads it: everybody may
   max_size: 1048576     # what a file tool carries at most in one call
   allowed_content_types: [text/markdown]
   metadata_schema:      # optional: `title` and `tags` make files findable by them
     type: object
     properties:
       title: { type: string }
       tags: { type: array, items: { type: string } }
   ```
   ```yaml
   # toolsets/support-docs.yaml
   id: support-docs
   name: Support documents
   actions: []           # always written, and always empty
   files:
     - file_type: policies
       operations: [list, get]      # its tools are list_policies and get_policies
   ```
   ```bash
   wayai push bases/knowledge--dev --dry-run
   wayai push bases/knowledge--dev
   ```
3. **Carry them to production**, after the user's yes to what the dry run says:
   ```bash
   wayai bases promote knowledge --from knowledge--dev --dry-run
   wayai bases promote knowledge --from knowledge--dev
   ```
   A promotion carries file types and toolsets, never a file.
4. **Put the documents into production**, and copy them to the preview, where they are not there yet:
   ```bash
   wayai files pull policies --base knowledge           # makes ./policies/
   wayai files push policies --base knowledge           # after you wrote the documents there: shows the changes, then asks
   wayai knowledge refresh-preview --org <org_id> --base knowledge
   ```
5. **Connect the hub.** In the preview hub's `hub.yaml`, push it, and bind it:
   ```yaml
   connections:
     - name: documents
       type: Tool
       service: Base Toolset
       settings: { toolset: support-docs, base: knowledge--dev }
   ```
   ```bash
   wayai bind-toolset-connection --hub <hub> --connection documents
   ```
6. **Give the agent the tools**, in `agents/<agent>.yaml`, and push again:
   ```yaml
   tools:
     native: [list_files, read_file]
     mcp:
       - { name: list_policies, connection: documents }
       - { name: get_policies, connection: documents }
   ```
   With both pairs, the files are at `data/policies/…` and the agent uses `list_files` and `read_file` alone. Name the
   path in its instructions: "For refunds, read `data/policies/refunds.md`."
7. **After the hub is published**, bind production's connection too, as no push or publish binds a knowledge base's: `wayai bind-toolset-connection --hub <production hub>
   --connection documents`. A publish never carries a binding.

## File types

A file type is a folder of the knowledge base with rules of its own: `max_size`, `allowed_content_types`, an optional
`metadata_schema`, and `shared`. Write it in the preview and promote it.

- **`shared: true` opens its files to everybody** whom a hub's agents and pages serve, customers too. Without it a
  [customer-facing](access.md#who-is-customer-facing) agent or a user page finds nothing. There is no mark for a single
  folder: what customers may not read goes into a file type of its own. **Never mark one that holds one person's papers.**
- Changed rules hold for later writes. Files that are there are not checked again.
- **Deleting one deletes its files.** A push only does so with `--prune`, and a promotion is refused while production
  holds a file of it.
- An id is letters, digits, `.`, `-` and `_`, and never changes.

## Keep the documents as a folder

`wayai files pull` writes a file type, or one folder of it (`--folder hr`), to disk. `wayai files push` shows what
changed, asks, and sends it. So documents live in git and are reviewed as a diff.

- **They write the base that `--base` names, production too.** Documents are data, not configuration.
- **Keep `.wayai-files.json`**, which a pull writes beside the files. It says which versions you saw.
- **What the base changed since your pull is a conflict**: it is listed and not written, and the rest goes through. Copy your file
  elsewhere, run `wayai files pull … --overwrite`, bring the two together, and push again.
- **A file that you delete stays on the base** unless you push with `--prune`.
- In a script add `-y`. Every other rule and option: `wayai files pull --help`, `wayai files push --help`.

For one file: `wayai files put`, `get`, `list`, `mv`, `rm`, `history` and `diff`. Every change is kept as a version.
`wayai files put … --content-type text/markdown --metadata '{"title": "Refunds"}'` sets what a folder push does not: the
metadata. Name the content type, which the file type must allow: `put` does not read it from the file's name.

## File tools

A toolset's `files` has one entry for each file type and folder:
`{ file_type, path_prefix?, operations, name?, names?, description_override? }`. Each operation is one tool, `<operation>_<name>`,
and `name` is the file type unless you say otherwise. The same in JSON, for a toolset without files on disk:

```bash
wayai toolsets upsert handbook --base knowledge--dev --config '{
  "name": "Handbook",
  "actions": [],
  "files": [
    { "file_type": "policies", "path_prefix": "public", "operations": ["list", "get"] },
    { "file_type": "policies", "path_prefix": "drafts", "operations": ["list", "get", "put"], "name": "drafts" }
  ]
}'
```

- **`path_prefix` is the tool's whole reach**: a path outside it is refused. Leave it out for the whole file type.
- **`list`** finds by file name or `title` (`query`), by `tags`, and by other metadata (`metadata_filter`), a page at a time.
- **`get`** answers the content and its `version`: a text as it is, anything else as base64.
- **`put`** writes. With the `version` that was read it replaces only that version. Without one it only makes a new file.
  An agent that also holds `write_file` and `edit_file` writes under `data/` with these.
- **`delete`** needs the `version` too. A file type whose `delete` tool an agent holds is not at `data/`.
- **1 MiB a call.** An agent takes a larger or a binary file into its [code sandbox](../agents/native-tools.md#code-sandbox-tools).
- **An agent for customers, and a user page, only read**: a toolset with `put` or `delete` is refused for them.
- `get_url` and `put_url` answer a link to a file. A hub's agents and pages never get them.
- After a change of the toolset, run `wayai sync-mcp --connection documents`. On production, promote the base and bind again.

## Refresh the preview's documents

`wayai knowledge refresh-preview --org <org_id> --base <knowledge base>` makes the preview's files equal to production's. It replaces what the
preview changed and removes what only the preview has. Nothing runs it for you: run it when the preview should be up to date again. The preview needs production's file types first.

## Good to know

- **A preview hub reads the preview's documents**, a production hub production's.
- **A page** can show or save a document through a `get` tool: [images](../pages.md#showing-an-image-from-a-file),
  [saving](../pages.md#saving-a-bases-file-for-the-person), [PDFs](../pages.md#opening-a-bases-pdf).
- **Two knowledge bases on one agent**: a file type of the same id is mounted from one of them only. Give the tools of the
  other names of their own (`name`).
- **A file on a business record**, such as a photo of an order, is not a document: a Postgres base has
  [a column for it](postgres-bases.md#files-of-a-conversation).
- `wayai knowledge migrate` and `cut-over` are gone, with the knowledge resources that they moved.
