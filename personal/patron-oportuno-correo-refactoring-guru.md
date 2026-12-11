# Correo a Refactoring Guru — borrador listo para enviar

Para: support@refactoring.guru (canal que indica su Content Usage Policy).
Actualizado el 22-nov-2026: empresa Hefesto (no KraftDo) y licencia Apache-2.0 ya decidida.

Antes de enviar:
- La última frase ("my main reference for years"): déjala solo si es cierta.
- La razón social de Hefesto no está confirmada: el borrador dice solo "Hefesto"; agrega el tipo de sociedad si corresponde.
- Guarda la respuesta: es la autorización expresa (art. 18) y debe quedar archivada junto al catálogo.

```text
Subject: Permission request: using Refactoring.Guru content in an open-source developer tool

Hello,

My name is César Bugueño, a software developer from Chile (Hefesto).
I am writing to request permission, as described in your Content Usage Policy.

What I am building
A free, open-source static analysis tool for developers and AI coding
agents, called patron-oportuno. It measures code as it is being written
(method length, branching, parameter count, coupling) and, when a threshold
is crossed, suggests the design pattern or refactoring that fits, with a
link to the corresponding page on Refactoring.Guru. It runs locally as a
CLI, as a Claude Code hook and as an MCP server.

What I would like to use
For each design pattern, code smell and refactoring technique on your site:
- its name and category,
- a short summary of its intent, applicability and trade-offs,
- the URL of the specific page, shown with every suggestion.

I would not use any illustrations, code examples or ebook content.

How it would be used
- Stored as a structured catalog (JSON) distributed with the tool.
- Every entry credits Refactoring.Guru and Alexander Shvets and links to
  the specific source page.
- The tool is free of charge and licensed under Apache-2.0. The repository
  would be public on GitHub; your content would be clearly marked as yours
  and kept under whatever terms you set, separate from the Apache-2.0 code.

Questions
1. May I distribute such a catalog with summaries derived from your pages,
   with attribution and links as described?
2. If so, do you require a specific attribution text or license notice?
3. May the tool periodically check your site (at a low request rate) to
   detect new or changed pages, so the catalog stays current?
4. If summaries are not acceptable, would a catalog containing only names,
   categories and links to your pages be fine?

If you prefer different terms, or would rather I write all descriptions
myself and only link to your pages, I will follow that.

Thank you for the site; it has been my main reference for years.

Best regards,
César Bugueño
Hefesto, Chile
```
