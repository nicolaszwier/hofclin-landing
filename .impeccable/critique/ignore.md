# Critique ignore list

Findings the owner has decided to keep. Critiques drop matching findings silently.

- Home security card backup wording ("Vários backups por dia" in src/components/home/SecuritySection.astro) is deliberately non-numeric. /seguranca and the FAQ carry the specifics. Decided 2026-12-08.
- Footer company email in src/config/site.ts (`site.company.email`) stays as is until a domain mailbox exists. Decided 2026-12-08.
