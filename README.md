![](https://img.shields.io/badge/Built%20with%20%E2%9D%A4%EF%B8%8F-at%20Technologiestiftung%20Berlin-blue)

<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->

[![All Contributors](https://img.shields.io/badge/all_contributors-2-orange.svg?style=flat-square)](#contributors-)

<!-- ALL-CONTRIBUTORS-BADGE:END -->

# parla-document-processor

This repository contains scripts for pre-processing PDF files for later use in the explorational project _Parla_. It offers a generic way of importing / registering and processing PDF documents. For the use case of _Parla_, the publicly accessible PDF documents of "Schriftliche Anfragen" and "Hauptausschussprotokolle" are used.

## Prerequisites / External Services

- Running and accessible Supabase database with the schema defined in https://github.com/technologiestiftung/parla-api
- [Mistral](https://docs.mistral.ai/) account and API key (used for summaries, tags and embeddings). Any other OpenAI-compatible API offering chat completions and embeddings works as well.
- [LLamaParse](https://docs.llamaindex.ai/en/stable/llama_cloud/llama_parse/) account and API key
- Needs some libraries to be able to install the transitive dependency canvas, see https://www.npmjs.com/package/canvas#compiling. For macOS:
  ```bash
  brew install pkg-config cairo pango libpng jpeg giflib librsvg pixman python-setuptools
  ```

## Features

- Register relevant documents from various data sources, see [./src/importers](./src/importers). Registering documents means storing their download URL and possible metadata in the database.
- Process registered documents by

  1. Downloading the PDF
  2. Extracting text (Markdown) content from the PDF via [LLamaParse API](https://docs.llamaindex.ai/en/stable/llama_cloud/llama_parse/)
  3. Generating a summary of the PDF content via the configured LLM API
  4. Generating a list of tags describing the PDF content via the configured LLM API
  5. Generating embedding vectors of each PDF page via the configured LLM API

- Regenerate embeddings both for chunks and summaries. This is necessary when switching to a different embedding model or provider (we use Mistral). Regenerating the embeddings is done in the `run_regenerate_embeddings.ts` script and performs the following steps:

  - For each chunk in `processed_document_chunks`, generate embedding with the (new) model set in env variable `LLM_EMBEDDING_MODEL` and store in column `embedding_temp`.
  - For each summary in `processed_document_summaries`, generate embedding with the (new) model set in env variable `LLM_EMBEDDING_MODEL` and store in column `summary_embedding_temp`.
  - After doing so, the API (https://github.com/technologiestiftung/parla-api) must be changed to use the new model as well.
  - The final migration must happen simultaneously with the API changes by renaming the columns:
    ```
    ALTER TABLE processed_document_chunks rename column embedding to embedding_old;
    ALTER TABLE processed_document_chunks rename column embedding_temp to embedding;
    ALTER TABLE processed_document_chunks rename column embedding_old to embedding_temp;
    ```
    and
    ```
    ALTER TABLE processed_document_summaries rename column summary_embedding to summary_embedding_old;
    ALTER TABLE processed_document_summaries rename column summary_embedding_temp to summary_embedding;
    ALTER TABLE processed_document_summaries rename column summary_embedding_old to summary_embedding_temp;
    ```
  - After swapping the columns, the indices must be regenerated, see section [**Periodically regenerate indices**]

## Limitations

- Only PDF documents are supported
- The download URL of the documents must be publicly accessible

## Environment variables

See [.env.sample](.env.sample)

```
# Supabase Configuration
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_DB_CONNECTION=

# LLM Configuration (summaries, tags and embeddings), any OpenAI-compatible API, e.g. Mistral
LLM_API_KEY=
LLM_BASE_URL=https://api.mistral.ai/v1
LLM_CHAT_MODEL=
# Optional, sent as reasoning_effort (e.g. low) if set; leave empty for models without reasoning
LLM_CHAT_REASONING_EFFORT=
# Context window of the chat model in tokens (e.g. 128000), larger documents are summarized in parts
LLM_CHAT_CONTEXT_WINDOW=
LLM_EMBEDDING_MODEL=

# Directory for processing temporary files
PROCESSING_DIR=

ALLOW_DELETION=false

# Max limit for the number of pages to process (with fallback strategy)
MAX_PAGES_LIMIT=5000

# Limit for the number of pages to process with LLamaParse
MAX_PAGES_FOR_LLM_PARSE_LIMIT=128

# LLamaParse Token (get via LlamaParse Cloud)
LLAMA_PARSE_TOKEN=

# Max number of documents to process in one run (for limiting the maximum runtime)
MAX_DOCUMENTS_TO_PROCESS_IN_ONE_RUN=

# Max number of documents to import in one run (for limiting the maximum runtime)
MAX_DOCUMENTS_TO_IMPORT_PER_DOCUMENT_TYPE=

```

## Run locally

**⚠️ Warning: Running those scripts on many PDF documents will result in significant costs. ⚠️**

- Setup `.env` file based on `.env.sample`
- Run `npm ci` to install dependencies
- Run `npx tsx ./src/run_import.ts` to register the documents
- Run `npx tsx ./src/run_process.ts` to process all unprocessed documents

## Run on a schedule

The GitHub workflow [process_documents_schedule.yml](.github/workflows/process_documents_schedule.yml) registers and processes new documents for the `production` environment every night at 03:30 (Europe/Berlin). Use [process_documents_workflow_dispatch.yml](.github/workflows/process_documents_workflow_dispatch.yml) to start a run manually for `production` or `staging`.

## Periodically regenerate indices

The indices on the `processed_document_chunks` and `processed_document_summaries` tables need be regenerated upon arrival of new data.
This is because the `lists` parameter should be changed accordingly to https://github.com/pgvector/pgvector. To do this, we use the `pg_cron` extension available: https://github.com/citusdata/pg_cron. To schedule the regeneration of indices, we create two jobs which use functions defined in the API and database definition: https://github.com/technologiestiftung/parla-api.

```
select cron.schedule (
    'regenerate_embedding_indices_for_chunks',
    '30 5 * * *',
    $$ SELECT * from regenerate_embedding_indices_for_chunks() $$
);

select cron.schedule (
    'regenerate_embedding_indices_for_summaries',
    '30 5 * * *',
    $$ SELECT * from regenerate_embedding_indices_for_summaries() $$
);
```

## Related repositories

- API and database definition: https://github.com/technologiestiftung/parla-api
- _Parla_ frontend: https://github.com/technologiestiftung/parla-frontend

## Contributors ✨

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://fabianmoronzirfas.me/"><img src="https://avatars.githubusercontent.com/u/315106?v=4?s=100" width="100px;" alt="Fabian Morón Zirfas"/><br /><sub><b>Fabian Morón Zirfas</b></sub></a><br /><a href="https://github.com/technologiestiftung/parla-document-processor/commits?author=ff6347" title="Code">💻</a> <a href="#ideas-ff6347" title="Ideas, Planning, & Feedback">🤔</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/Jaszkowic"><img src="https://avatars.githubusercontent.com/u/10830180?v=4?s=100" width="100px;" alt="Jonas Jaszkowic"/><br /><sub><b>Jonas Jaszkowic</b></sub></a><br /><a href="https://github.com/technologiestiftung/parla-document-processor/commits?author=Jaszkowic" title="Code">💻</a> <a href="#ideas-Jaszkowic" title="Ideas, Planning, & Feedback">🤔</a> <a href="#infra-Jaszkowic" title="Infrastructure (Hosting, Build-Tools, etc)">🚇</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!

## Credits

<table>
  <tr>
    <td>
      Made by <a href="https://citylab-berlin.org/de/start/">
        <br />
        <br />
        <img width="200" src="https://logos.citylab-berlin.org/logo-citylab-berlin.svg" />
      </a>
    </td>
    <td>
      A project by <a href="https://www.technologiestiftung-berlin.de/">
        <br />
        <br />
        <img width="150" src="https://logos.citylab-berlin.org/logo-technologiestiftung-berlin-de.svg" />
      </a>
    </td>
    <td>
      Supported by <a href="https://www.berlin.de/rbmskzl/">
        <br />
        <br />
        <img width="80" src="https://logos.citylab-berlin.org/logo-berlin-senatskanzelei-de.svg" />
      </a>
    </td>
  </tr>
</table>

## Related Projects

- https://github.com/technologiestiftung/parla-frontend
- https://github.com/technologiestiftung/parla-api
